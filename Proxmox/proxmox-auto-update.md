# Automazione Aggiornamenti Cluster Proxmox VE e PBS

## Indice
1. [Panoramica e Strategia](#panoramica)
2. [Metodo 1: Script Bash + Cron (Semplice)](#metodo-1)
3. [Metodo 2: Ansible (Professionale)](#metodo-2)
4. [Metodo 3: GUI Proxmox con Scheduling](#metodo-3)
5. [Best Practices e Safety](#best-practices)
6. [Monitoring e Alerting](#monitoring)

---

## Panoramica e Strategia {#panoramica}

### Architettura Target
```
Cluster Proxmox VE (4 nodi)
├─ pve-node1 (master)
├─ pve-node2
├─ pve-node3
└─ pve-node4

Proxmox Backup Server (2 nodi)
├─ pbs-node1
└─ pbs-node2
```

### Strategia Aggiornamento Consigliata

**IMPORTANTE:** Non aggiornare MAI tutti i nodi contemporaneamente!

**Rolling Update Approach:**
1. PBS nodes (backup prima)
2. PVE nodes uno alla volta
3. Verifica cluster health tra ogni nodo
4. Riavvio solo se necessario (kernel updates)

**Timing Consigliato:**
- **Maintenance Window:** Notturno (2:00-6:00 AM)
- **Frequenza:** Settimanale per security updates
- **Full upgrade:** Mensile o su notification critica

---

## Metodo 1: Script Bash + Cron (Semplice) {#metodo-1}

### 1.1 Script Base su Singolo Nodo

```bash
#!/bin/bash
#
# Proxmox Auto-Update Script
# File: /usr/local/bin/proxmox-auto-update.sh
#

set -euo pipefail

# Configurazione
LOG_FILE="/var/log/proxmox-auto-update.log"
EMAIL_TO="admin@example.com"
HOSTNAME=$(hostname)
REBOOT_REQUIRED_FILE="/var/run/reboot-required"
WAIT_BEFORE_REBOOT=300  # 5 minuti

# Funzioni logging
log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1" | tee -a "$LOG_FILE"
}

error() {
    echo "[ERROR] $1" | tee -a "$LOG_FILE"
    # Invia email di errore
    echo "$1" | mail -s "Proxmox Update Error on $HOSTNAME" "$EMAIL_TO"
    exit 1
}

success() {
    echo "[SUCCESS] $1" | tee -a "$LOG_FILE"
}

# Pre-update checks
pre_update_checks() {
    log "=== Pre-update checks su $HOSTNAME ==="
    
    # Check cluster status (solo per PVE)
    if command -v pvecm &> /dev/null; then
        log "Verifica cluster status..."
        if ! pvecm status | grep -q "Quorate.*Yes"; then
            error "Cluster non in quorum! Abort update."
        fi
        success "Cluster status: OK"
    fi
    
    # Check disk space
    local root_usage=$(df -h / | awk 'NR==2 {print $5}' | sed 's/%//')
    if [ "$root_usage" -gt 85 ]; then
        error "Spazio disco insufficiente: ${root_usage}% utilizzato"
    fi
    success "Disk space: OK (${root_usage}% used)"
    
    # Check load average
    local load=$(uptime | awk -F'load average:' '{print $2}' | awk '{print $1}' | sed 's/,//')
    local cpu_count=$(nproc)
    if (( $(echo "$load > $cpu_count" | bc -l) )); then
        log "WARNING: High load average: $load (CPUs: $cpu_count)"
    fi
}

# Backup configurazione
backup_configs() {
    log "Backup configurazioni..."
    local backup_dir="/var/backups/pre-update-$(date +%Y%m%d-%H%M%S)"
    mkdir -p "$backup_dir"
    
    # PVE configs
    if [ -d /etc/pve ]; then
        cp -r /etc/pve "$backup_dir/" 2>/dev/null || true
    fi
    
    # Network config
    cp -r /etc/network "$backup_dir/"
    
    # PBS configs (se PBS)
    if [ -d /etc/proxmox-backup ]; then
        cp -r /etc/proxmox-backup "$backup_dir/"
    fi
    
    success "Configurazioni salvate in $backup_dir"
}

# Update packages
perform_update() {
    log "=== Inizio aggiornamento pacchetti ==="
    
    # Update package list
    log "apt update..."
    if ! apt update 2>&1 | tee -a "$LOG_FILE"; then
        error "apt update fallito"
    fi
    
    # Check for updates
    local updates=$(apt list --upgradable 2>/dev/null | grep -c upgradable || true)
    log "Aggiornamenti disponibili: $updates"
    
    if [ "$updates" -eq 0 ]; then
        log "Nessun aggiornamento necessario"
        return 0
    fi
    
    # Perform upgrade
    log "apt full-upgrade..."
    DEBIAN_FRONTEND=noninteractive apt full-upgrade -y 2>&1 | tee -a "$LOG_FILE"
    
    # Clean up
    apt autoremove -y 2>&1 | tee -a "$LOG_FILE"
    apt autoclean 2>&1 | tee -a "$LOG_FILE"
    
    success "Aggiornamento completato"
}

# Check if reboot needed
check_reboot() {
    log "Verifica necessità riavvio..."
    
    if [ -f "$REBOOT_REQUIRED_FILE" ]; then
        log "⚠️  RIAVVIO NECESSARIO per kernel update"
        
        # Invia notifica
        echo "Sistema $HOSTNAME richiede riavvio dopo update. Riavvio programmato tra ${WAIT_BEFORE_REBOOT}s." | \
            mail -s "Proxmox: Reboot Required on $HOSTNAME" "$EMAIL_TO"
        
        # Per PVE: migra VM prima del reboot (opzionale)
        if command -v qm &> /dev/null; then
            migrate_vms_before_reboot
        fi
        
        # Countdown
        log "Riavvio tra ${WAIT_BEFORE_REBOOT} secondi..."
        sleep "$WAIT_BEFORE_REBOOT"
        
        log "Riavvio sistema..."
        reboot
    else
        log "Riavvio non necessario"
    fi
}

# Migra VMs (opzionale, per zero-downtime)
migrate_vms_before_reboot() {
    log "Migrazione VMs prima del riavvio..."
    
    local vms=$(qm list | awk 'NR>1 && $3=="running" {print $1}')
    
    if [ -z "$vms" ]; then
        log "Nessuna VM running da migrare"
        return
    fi
    
    # Trova nodo target con meno carico
    local target_node=$(pvecm nodes | grep -v "$(hostname)" | head -1 | awk '{print $1}')
    
    for vmid in $vms; do
        log "Migrazione VM $vmid a $target_node..."
        qm migrate "$vmid" "$target_node" --online || log "WARNING: Migrazione VM $vmid fallita"
    done
}

# Post-update verification
post_update_checks() {
    log "=== Post-update verification ==="
    
    # Check services
    local critical_services="pve-cluster pvedaemon pveproxy pvestatd"
    
    for service in $critical_services; do
        if systemctl is-active --quiet "$service" 2>/dev/null; then
            success "Service $service: running"
        else
            log "WARNING: Service $service not running (might not exist on this node)"
        fi
    done
    
    # Check cluster (PVE only)
    if command -v pvecm &> /dev/null; then
        if pvecm status | grep -q "Quorate.*Yes"; then
            success "Cluster quorum: OK"
        else
            error "Cluster quorum: LOST!"
        fi
    fi
}

# Send completion report
send_report() {
    local status=$1
    local report="/tmp/update-report-$HOSTNAME.txt"
    
    cat > "$report" <<EOF
Proxmox Update Report
=====================
Host: $HOSTNAME
Date: $(date)
Status: $status

Recent log entries:
$(tail -50 "$LOG_FILE")

System Status:
- Uptime: $(uptime)
- Memory: $(free -h | grep Mem)
- Disk: $(df -h /)

EOF
    
    if [ "$status" = "SUCCESS" ]; then
        mail -s "✓ Proxmox Update Completed on $HOSTNAME" "$EMAIL_TO" < "$report"
    else
        mail -s "✗ Proxmox Update Failed on $HOSTNAME" "$EMAIL_TO" < "$report"
    fi
    
    rm -f "$report"
}

# Main execution
main() {
    log "╔════════════════════════════════════════╗"
    log "║   Proxmox Auto-Update Script          ║"
    log "║   Host: $HOSTNAME                      ║"
    log "╚════════════════════════════════════════╝"
    
    # Lock per evitare esecuzioni multiple
    local lockfile="/var/lock/proxmox-auto-update.lock"
    exec 200>"$lockfile"
    flock -n 200 || error "Update già in esecuzione"
    
    trap "send_report FAILED" ERR
    
    pre_update_checks
    backup_configs
    perform_update
    post_update_checks
    check_reboot
    
    send_report SUCCESS
    success "Update completato con successo!"
}

main "$@"
```

**Installazione script:**

```bash
# Su ogni nodo (PVE e PBS)
cat > /usr/local/bin/proxmox-auto-update.sh <<'EOF'
[... script sopra ...]
EOF

chmod +x /usr/local/bin/proxmox-auto-update.sh

# Test manuale
/usr/local/bin/proxmox-auto-update.sh
```

### 1.2 Script di Orchestrazione Rolling Update

Per gestire l'aggiornamento sequenziale di tutti i nodi:

```bash
#!/bin/bash
#
# Proxmox Cluster Rolling Update Orchestrator
# Esegui su nodo management/workstation con accesso SSH a tutti i nodi
# File: /usr/local/bin/cluster-rolling-update.sh
#

set -euo pipefail

# Configurazione
PBS_NODES=("pbs-node1" "pbs-node2")
PVE_NODES=("pve-node1" "pve-node2" "pve-node3" "pve-node4")
SSH_USER="root"
WAIT_BETWEEN_NODES=300  # 5 minuti tra nodi
LOG_FILE="/var/log/cluster-rolling-update.log"

log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1" | tee -a "$LOG_FILE"
}

# Update singolo nodo
update_node() {
    local node=$1
    local node_type=$2  # "PBS" or "PVE"
    
    log "╔════════════════════════════════════════╗"
    log "║  Aggiornamento $node ($node_type)"
    log "╚════════════════════════════════════════╝"
    
    # Verifica raggiungibilità
    if ! ssh -o ConnectTimeout=5 "$SSH_USER@$node" "echo OK" &>/dev/null; then
        log "ERROR: Nodo $node non raggiungibile!"
        return 1
    fi
    
    # Esegui update script remoto
    if ssh "$SSH_USER@$node" "/usr/local/bin/proxmox-auto-update.sh"; then
        log "✓ $node aggiornato con successo"
        return 0
    else
        log "✗ $node aggiornamento fallito!"
        return 1
    fi
}

# Verifica cluster health prima di procedere
check_cluster_health() {
    log "Verifica cluster health..."
    
    # Check su primo nodo PVE
    local first_pve="${PVE_NODES[0]}"
    
    if ssh "$SSH_USER@$first_pve" "pvecm status | grep -q 'Quorate.*Yes'"; then
        log "✓ Cluster in quorum"
        return 0
    else
        log "✗ Cluster NON in quorum - ABORT!"
        return 1
    fi
}

# Main rolling update
main() {
    log "════════════════════════════════════════════════════"
    log "  Proxmox Cluster Rolling Update"
    log "  Start: $(date)"
    log "════════════════════════════════════════════════════"
    
    # Pre-flight check
    check_cluster_health || exit 1
    
    # Fase 1: Aggiorna PBS nodes
    log ""
    log "FASE 1: Aggiornamento Proxmox Backup Servers"
    log "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
    
    for pbs in "${PBS_NODES[@]}"; do
        update_node "$pbs" "PBS" || {
            log "ERRORE critico su $pbs - interrompo"
            exit 1
        }
        
        log "Attesa $WAIT_BETWEEN_NODES secondi prima del prossimo nodo..."
        sleep "$WAIT_BETWEEN_NODES"
    done
    
    # Fase 2: Aggiorna PVE nodes
    log ""
    log "FASE 2: Aggiornamento Proxmox VE Nodes"
    log "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
    
    for pve in "${PVE_NODES[@]}"; do
        # Verifica cluster prima di ogni nodo
        check_cluster_health || {
            log "Cluster unhealthy - PAUSA"
            exit 1
        }
        
        update_node "$pve" "PVE" || {
            log "ERRORE critico su $pve - interrompo"
            exit 1
        }
        
        # Verifica cluster dopo update
        check_cluster_health || {
            log "Cluster unhealthy dopo update $pve - PAUSA"
            exit 1
        }
        
        log "Attesa $WAIT_BETWEEN_NODES secondi prima del prossimo nodo..."
        sleep "$WAIT_BETWEEN_NODES"
    done
    
    # Final report
    log ""
    log "════════════════════════════════════════════════════"
    log "✓ Rolling update completato con successo!"
    log "  End: $(date)"
    log "════════════════════════════════════════════════════"
    
    # Invia report finale
    echo "Cluster rolling update completato con successo" | \
        mail -s "✓ Proxmox Cluster Update Completed" admin@example.com
}

main "$@"
```

### 1.3 Configurazione Cron

```bash
# Su ogni nodo PVE/PBS: update automatico settimanale
# File: /etc/cron.d/proxmox-auto-update

# Update ogni domenica alle 3:00 AM (orario scaglionato per nodo)
0 3 * * 0 root /usr/local/bin/proxmox-auto-update.sh >> /var/log/proxmox-auto-update.log 2>&1

# OPPURE orari scaglionati:
# pve-node1: domenica 2:00
# pve-node2: domenica 2:30
# pve-node3: domenica 3:00
# pve-node4: domenica 3:30
# pbs-node1: domenica 4:00
# pbs-node2: domenica 4:30
```

**Su nodo management (per rolling update orchestrato):**

```bash
# File: /etc/cron.d/cluster-rolling-update

# Rolling update prima domenica del mese alle 2:00 AM
0 2 1-7 * 0 root [ $(date +\%u) -eq 7 ] && /usr/local/bin/cluster-rolling-update.sh >> /var/log/cluster-rolling-update.log 2>&1
```

---

## Metodo 2: Ansible (Professionale) {#metodo-2}

### 2.1 Setup Ansible

**Su management workstation:**

```bash
# Installa Ansible
apt update
apt install -y ansible

# Crea directory struttura
mkdir -p ~/ansible-proxmox/{inventories,playbooks,roles,files}
cd ~/ansible-proxmox
```

### 2.2 Inventory File

```yaml
# File: inventories/production/hosts.yml

all:
  children:
    proxmox_backup:
      hosts:
        pbs-node1:
          ansible_host: 192.168.1.11
        pbs-node2:
          ansible_host: 192.168.1.12
    
    proxmox_ve:
      hosts:
        pve-node1:
          ansible_host: 192.168.1.21
        pve-node2:
          ansible_host: 192.168.1.22
        pve-node3:
          ansible_host: 192.168.1.23
        pve-node4:
          ansible_host: 192.168.1.24
  
  vars:
    ansible_user: root
    ansible_python_interpreter: /usr/bin/python3
```

### 2.3 Playbook Aggiornamento

```yaml
# File: playbooks/update-cluster.yml

---
- name: Proxmox Cluster Update - PBS Nodes First
  hosts: proxmox_backup
  serial: 1  # Un nodo alla volta
  become: yes
  
  tasks:
    - name: Pre-update - Check disk space
      shell: df -h / | awk 'NR==2 {print $5}' | sed 's/%//'
      register: disk_usage
      failed_when: disk_usage.stdout | int > 85
    
    - name: Pre-update - Backup configurations
      archive:
        path:
          - /etc/proxmox-backup
        dest: "/var/backups/pre-update-{{ ansible_date_time.date }}.tar.gz"
      when: "'proxmox_backup' in group_names"
    
    - name: Update apt cache
      apt:
        update_cache: yes
        cache_valid_time: 3600
    
    - name: Check for available updates
      shell: apt list --upgradable 2>/dev/null | grep -c upgradable || true
      register: updates_available
      changed_when: false
    
    - name: Display updates available
      debug:
        msg: "Updates available: {{ updates_available.stdout }}"
    
    - name: Perform full-upgrade
      apt:
        upgrade: full
        autoremove: yes
        autoclean: yes
      when: updates_available.stdout | int > 0
      register: upgrade_result
    
    - name: Check if reboot required
      stat:
        path: /var/run/reboot-required
      register: reboot_required_file
    
    - name: Reboot if needed
      reboot:
        msg: "Reboot required after update"
        pre_reboot_delay: 30
        post_reboot_delay: 60
        reboot_timeout: 600
      when: reboot_required_file.stat.exists
    
    - name: Wait for node to be reachable
      wait_for_connection:
        delay: 10
        timeout: 300
      when: reboot_required_file.stat.exists
    
    - name: Verify services after reboot
      service:
        name: "{{ item }}"
        state: started
      loop:
        - proxmox-backup
        - proxmox-backup-proxy
      when: 
        - "'proxmox_backup' in group_names"
        - reboot_required_file.stat.exists
    
    - name: Send notification
      mail:
        host: localhost
        to: admin@example.com
        subject: "PBS {{ inventory_hostname }} updated"
        body: "Update completed. Reboot: {{ 'Yes' if reboot_required_file.stat.exists else 'No' }}"
      delegate_to: localhost

- name: Proxmox Cluster Update - PVE Nodes
  hosts: proxmox_ve
  serial: 1  # Un nodo alla volta
  become: yes
  
  tasks:
    - name: Check cluster quorum before update
      shell: pvecm status | grep "Quorate" | grep -q "Yes"
      register: quorum_check
      failed_when: quorum_check.rc != 0
      changed_when: false
    
    - name: Pre-update - Backup PVE configs
      archive:
        path:
          - /etc/pve
          - /etc/network
        dest: "/var/backups/pre-update-{{ ansible_date_time.date }}.tar.gz"
    
    - name: Get running VMs
      shell: qm list | awk 'NR>1 && $3=="running" {print $1}'
      register: running_vms
      changed_when: false
    
    - name: Display running VMs
      debug:
        msg: "Running VMs: {{ running_vms.stdout_lines }}"
    
    - name: Update apt cache
      apt:
        update_cache: yes
        cache_valid_time: 3600
    
    - name: Perform full-upgrade
      apt:
        upgrade: full
        autoremove: yes
        autoclean: yes
      register: upgrade_result
    
    - name: Check if reboot required
      stat:
        path: /var/run/reboot-required
      register: reboot_required_file
    
    # Opzionale: Migra VMs prima del reboot
    - name: Migrate VMs before reboot (optional)
      shell: |
        TARGET=$(pvecm nodes | grep -v "{{ inventory_hostname }}" | head -1 | awk '{print $3}')
        for vmid in {{ running_vms.stdout }}; do
          qm migrate $vmid $TARGET --online || echo "Migration $vmid failed"
        done
      when: 
        - reboot_required_file.stat.exists
        - running_vms.stdout_lines | length > 0
      ignore_errors: yes
    
    - name: Reboot if needed
      reboot:
        msg: "Reboot required after update"
        pre_reboot_delay: 60
        post_reboot_delay: 120
        reboot_timeout: 900
      when: reboot_required_file.stat.exists
    
    - name: Wait for node to be reachable
      wait_for_connection:
        delay: 30
        timeout: 600
      when: reboot_required_file.stat.exists
    
    - name: Verify cluster after reboot
      shell: pvecm status | grep "Quorate" | grep -q "Yes"
      register: quorum_check_after
      retries: 5
      delay: 30
      until: quorum_check_after.rc == 0
      when: reboot_required_file.stat.exists
    
    - name: Verify critical services
      service:
        name: "{{ item }}"
        state: started
      loop:
        - pve-cluster
        - pvedaemon
        - pveproxy
        - pvestatd
    
    - name: Send notification
      mail:
        host: localhost
        to: admin@example.com
        subject: "PVE {{ inventory_hostname }} updated"
        body: |
          Update completed on {{ inventory_hostname }}
          Reboot: {{ 'Yes' if reboot_required_file.stat.exists else 'No' }}
          Cluster quorum: OK
      delegate_to: localhost
```

### 2.4 Playbook per Update Sicuro (con approvazione manuale)

```yaml
# File: playbooks/safe-update-cluster.yml

---
- name: Proxmox Safe Update with Manual Approval
  hosts: all
  serial: 1
  become: yes
  
  vars_prompt:
    - name: confirm_update
      prompt: "Update {{ inventory_hostname }}? (yes/no)"
      private: no
  
  tasks:
    - name: Check confirmation
      fail:
        msg: "Update cancelled by user"
      when: confirm_update != "yes"
    
    - name: Include update tasks
      include_tasks: tasks/update-node.yml
```

### 2.5 Esecuzione Ansible

```bash
# Test connettività
ansible all -i inventories/production/hosts.yml -m ping

# Dry-run (check mode)
ansible-playbook -i inventories/production/hosts.yml playbooks/update-cluster.yml --check

# Esecuzione reale
ansible-playbook -i inventories/production/hosts.yml playbooks/update-cluster.yml

# Con approvazione manuale
ansible-playbook -i inventories/production/hosts.yml playbooks/safe-update-cluster.yml

# Update solo PBS nodes
ansible-playbook -i inventories/production/hosts.yml playbooks/update-cluster.yml --limit proxmox_backup

# Update solo specifico nodo
ansible-playbook -i inventories/production/hosts.yml playbooks/update-cluster.yml --limit pve-node1
```

### 2.6 Ansible Cron Schedule

```bash
# File: /etc/cron.d/ansible-proxmox-update

# Update automatico prima domenica del mese
0 2 1-7 * 0 root [ $(date +\%u) -eq 7 ] && cd /root/ansible-proxmox && ansible-playbook -i inventories/production/hosts.yml playbooks/update-cluster.yml >> /var/log/ansible-proxmox-update.log 2>&1
```

---

## Metodo 3: GUI Proxmox con Scheduling {#metodo-3}

### 3.1 Configurazione via Web GUI

Proxmox 8.x ha supporto nativo per scheduled updates.

**Datacenter → Updates:**
1. Click su nodo
2. Updates → Repositories (verifica repos attivi)
3. Updates → Packages
4. Refresh package list
5. Upgrade (manuale)

**Per scheduling automatico via GUI:**

```bash
# Install proxmox-auto-updates package (se disponibile)
apt install proxmox-auto-updates

# Configure via /etc/apt/apt.conf.d/50unattended-upgrades
```

### 3.2 Unattended Upgrades (Security Only)

Per aggiornamenti automatici solo security:

```bash
# Installa su ogni nodo
apt install unattended-upgrades apt-listchanges

# Configura
dpkg-reconfigure -plow unattended-upgrades

# Edit config
nano /etc/apt/apt.conf.d/50unattended-upgrades
```

```bash
# File: /etc/apt/apt.conf.d/50unattended-upgrades

Unattended-Upgrade::Origins-Pattern {
    "origin=Debian,codename=${distro_codename},label=Debian-Security";
    "origin=Proxmox,codename=${distro_codename}";
};

Unattended-Upgrade::AutoFixInterruptedDpkg "true";
Unattended-Upgrade::MinimalSteps "true";
Unattended-Upgrade::Remove-Unused-Kernel-Packages "true";
Unattended-Upgrade::Remove-Unused-Dependencies "true";
Unattended-Upgrade::Automatic-Reboot "false";  # NON riavviare automaticamente
Unattended-Upgrade::Automatic-Reboot-Time "03:00";
Unattended-Upgrade::Mail "admin@example.com";
Unattended-Upgrade::MailReport "on-change";
```

```bash
# File: /etc/apt/apt.conf.d/20auto-upgrades

APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
APT::Periodic::AutocleanInterval "7";
```

---

## Best Practices e Safety {#best-practices}

### 5.1 Pre-Update Checklist

```
☐ Backup cluster configuration
☐ Verify cluster quorum
☐ Check disk space (>15% free)
☐ Verify all nodes reachable
☐ Check for running critical VMs
☐ Maintenance window comunicato
☐ Rollback plan pronto
```

### 5.2 Durante Update

**DO:**
- ✅ Aggiorna un nodo alla volta
- ✅ Verifica cluster health tra nodi
- ✅ Mantieni quorum durante update
- ✅ Log tutto
- ✅ Monitor attivo

**DON'T:**
- ❌ Mai aggiornare tutti i nodi insieme
- ❌ Mai update senza backup
- ❌ Mai riavvio forzato senza VM migration
- ❌ Mai update durante business hours

### 5.3 Gestione Riavvii

**Strategia Riavvii Kernel Updates:**

```bash
# Option 1: Schedule reboot (consigliato)
# Dopo update, se reboot needed:
shutdown -r +60 "System reboot for kernel update in 60 minutes"

# Option 2: Live patching (Proxmox subscription)
# Ksplice/Kpatch per security patches senza reboot

# Option 3: Rolling reboot
# Usa script che migra VMs e riavvia nodo per nodo
```

### 5.4 Rollback Strategy

Se update causa problemi:

```bash
# 1. Snapshot LVM root prima update (se possibile)
lvcreate -L10G -s -n root-snapshot /dev/pve/root

# 2. Rollback apt
apt install apt-clone
apt-clone clone system-state
# In caso problemi:
apt-clone restore system-state.tar.gz
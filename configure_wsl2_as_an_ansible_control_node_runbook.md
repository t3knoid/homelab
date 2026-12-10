---
title: "Configure WSL2 as an Ansible Control Node Runbook"
---

# 🧰 Configure WSL2 as an Ansible Control Node Runbook

## 🎯 Purpose

Provision **WSL2 (Ubuntu 26.04)** on a Windows 11 workstation and configure it as an **Ansible control node** capable of managing Linux and Windows hosts, with persistent mirrored networking, local Pi-hole DNS resolution, and inbound SSH on port 22.

---

## 🧩 Prerequisites

- Windows 11 workstation (22H2 or newer)  
- Administrator access in PowerShell  
- Virtualization enabled  
- Pi-hole or equivalent local DNS server (optional but recommended)  
- Existing Ansible control node (for automated remote configuration steps)  
- Docker Desktop for Windows (optional, for containerized testing)

---

## 🏗️ Install & Configure WSL2 Networking

### 1. Install Ubuntu 26.04
- Open **PowerShell as Administrator**  
- Install Ubuntu 26.04:

  ```powershell
  wsl --install -d Ubuntu-26.04
  ```
  *(If `Ubuntu-26.04` is not yet listed under `wsl --list --online`, run `wsl --install -d Ubuntu` and upgrade inside the distro.)*

- When prompted:
  - Set default user to **ansible**
  - Set password

> ❗ **IMPORTANT**  
> The `ansible` user is required for automated configuration. If the user was created without a home directory or bash shell, run `sudo mkhomedir_helper ansible && sudo usermod -s /bin/bash ansible`.

### 2. Enable Mirrored Networking & Host Loopback
Enable mirrored networking so WSL shares the Windows host's network stack directly without fragile `netsh` port-forwarding rules, and enable host loopback so Windows can reach WSL via its own LAN IP.

> ❗ **IMPORTANT**  
> `hostAddressLoopback=true` must be placed under the `[experimental]` section in `.wslconfig` to avoid `Unknown key 'wsl2.hostAddressLoopback'` warnings.

Run in **PowerShell**:

{% raw %}
```powershell
Set-Content -Path "$env:USERPROFILE\.wslconfig" -Value "[wsl2]`nnetworkingMode=mirrored`n`n[experimental]`nhostAddressLoopback=true"
```
{% endraw %}

### 3. Free Port 22 & Configure Windows Firewalls
Disable Windows' built-in OpenSSH Server so WSL Ubuntu 26.04 can bind exclusively to port 22, then open TCP port 22 in both the Hyper-V firewall and Windows Defender Firewall.

Run in **PowerShell (Administrator)**:

{% raw %}
```powershell
# Disable Windows built-in SSH server to free port 22
Stop-Service sshd -Force -ErrorAction SilentlyContinue
Set-Service -Name sshd -StartupType Disabled -ErrorAction SilentlyContinue

# Allow inbound TCP port 22 through the Hyper-V firewall
New-NetFirewallHyperVRule -Name "WSL-SSH-22" -DisplayName "WSL SSH Port 22" -Direction Inbound -VMCreatorId "{40E0AC32-46A5-438A-A0B2-2B479E8F2E90}" -Protocol TCP -LocalPorts 22 -Action Allow

# Allow inbound TCP port 22 through Windows Defender Firewall
New-NetFirewallRule -DisplayName "Allow Inbound SSH Port 22" -Direction Inbound -LocalPort 22 -Protocol TCP -Action Allow
```
{% endraw %}
*(Note: Under `networkingMode=mirrored`, Windows' `iphlpsvc` service automatically binds to `0.0.0.0:22` to mirror WSL's listening port.)*

### 4. Optional — Docker Desktop Integration
If using Docker Desktop on Windows:
1. Open **Docker Desktop → Settings → Resources → WSL Integration**  
2. Toggle on **Ubuntu-26.04** and click **Apply & restart**

### Optional — Change Default User Later
{% raw %}
```powershell
ubuntu config --default-user <username>
wsl --shutdown
wsl -d Ubuntu-26.04
```
{% endraw %}

---

## 🚀 Launch WSL2 & Standardize Shell

### Steps
- Open **Windows Terminal** (In **Settings → Ubuntu-26.04 Profile → Starting directory**, uncheck **Use parent process directory** and set to `~` so WSL does not start in `/mnt/c/WINDOWS/system32`).
- Start Ubuntu:

  ```powershell
  wsl -d Ubuntu-26.04 ~
  ```

- Ensure skeleton files and a directory guard exist in `~/.bashrc`:

  ```bash
  cp -n /etc/skel/.profile /etc/skel/.bashrc ~/

  cat << 'EOF' >> ~/.bashrc

  # Redirect to Linux home if launched from Windows system directories
  if [| "$PWD" == "/mnt/c/Users/"* ]("$pwd"_==_"/mnt/c/windows/system32".md); then
      cd ~
  fi
  EOF
  ```

---

## 🔄 Update Linux Packages

### Steps
Run inside WSL Ubuntu:

{% raw %}
```bash
sudo apt update && sudo apt upgrade -y
```
{% endraw %}

---

## 🔐 Configure Passwordless Sudo & Group GID

### Steps
- Ensure the `ansible` group exists and has your standardized GID (optional):

  ```bash
  sudo groupadd -f ansible
  # Optional: standardize GID (verify availability first with `getent group <new_gid>`)
  # sudo groupmod -g <new_gid> ansible
  sudo usermod -aG ansible ansible
  ```

- Create a validated sudoers drop-in file:

  ```bash
  echo "%ansible ALL=(ALL:ALL) NOPASSWD:ALL" | sudo tee /etc/sudoers.d/99_ansible
  sudo chmod 0440 /etc/sudoers.d/99_ansible
  sudo visudo -c
  ```

---

## 🏷️ Set WSL Hostname & Local DNS (`/etc/wsl.conf` & `/etc/resolv.conf`)

### 1. Configure `/etc/wsl.conf`
Set the hostname, default user, and disable auto-generation of `/etc/hosts` and `/etc/resolv.conf` so WSL does not overwrite custom network settings on reboot. *(Ensure all network keys sit strictly under `[network]`.)*

{% raw %}
```bash
sudo tee /etc/wsl.conf > /dev/null << 'EOF'
[network]
hostname = dev-0
generateHosts = false
generateResolvConf = false

[user]
default = ansible
EOF
```
{% endraw %}

### 2. Update `/etc/hosts`
Map your hostname to `127.0.1.1` to prevent `sudo` host resolution warnings:

{% raw %}
```bash
sudo tee /etc/hosts > /dev/null << 'EOF'
127.0.0.1 localhost
127.0.1.1 dev-0
EOF
```
{% endraw %}

### 3. Configure Static Pi-hole DNS & Search Domain
Point WSL directly to your Pi-hole server and configure a `search` domain so short hostnames (like `ansible-0` or `dev-0`) automatically append your local FQDN suffix without falling back to external DNS servers that return `NXDOMAIN`.

Replace `<pihole_ip>` (e.g., `192.168.20.253`) and `<local_domain>` (e.g., `home.arpa` or `lan`):

{% raw %}
```bash
sudo chattr -i /etc/resolv.conf 2>/dev/null || true
sudo rm -f /etc/resolv.conf
sudo tee /etc/resolv.conf > /dev/null << 'EOF'
search <local_domain>
nameserver <pihole_ip>
EOF
sudo chattr +i /etc/resolv.conf
```
{% endraw %}

### 4. Restart WSL
From **Windows PowerShell**:

{% raw %}
```powershell
wsl --shutdown
wsl -d Ubuntu-26.04 ~
```
{% endraw %}

---

## 🔐 Enable External SSH Access (Inside WSL)

### Steps
Install OpenSSH Server and disable Ubuntu 26.04's socket activation (`ssh.socket`) so `sshd.service` binds directly to port 22:

{% raw %}
```bash
sudo apt install -y openssh-server
sudo ssh-keygen -A

sudo tee /etc/ssh/sshd_config.d/wsl-custom.conf > /dev/null << 'EOF'
Port 22
ListenAddress 0.0.0.0
PasswordAuthentication yes
EOF

sudo systemctl disable --now ssh.socket
sudo systemctl enable --now ssh.service
```
{% endraw %}

> ❗ **IMPORTANT**  
> With mirrored networking active, SSH is now directly reachable on port 22 using the **Windows host IP** or `localhost` (`ssh ansible@<windows_ip>`), without needing `netsh` port-forwarding rules.

---

## 🌐 Add Host to DNS (Pi-hole)

### Steps
- Open Pi-hole → **Local DNS → DNS Records**  
- Add:
  - **Domain:** WSL FQDN (e.g., `dev-0.<local_domain>`)  
  - **IP:** Windows host IP  
- Save record

### Verify
{% raw %}
```bash
nslookup dev-0
```
{% endraw %}

---

## ⚙️ Update Ansible Inventory (On Existing Control Node)

### Add to `global_ip_addresses`
Edit `roles/global/vars/main.yml`:

{% raw %}
```yaml
global_ip_addresses:
  dev-0: 192.168.2.120
```
{% endraw %}

### Add to Inventory Group
Edit `inventory/ansible/inventory.ini`:

{% raw %}
```ini
[wsl]
dev-0
```
{% endraw %}

---

## 🛠️ Configure WSL Host Using Ansible

> ❗ **IMPORTANT**  
> Confirm SSH access to the WSL host using the Windows host IP (`ssh ansible@<windows_ip>`) before running playbooks.

### Bootstrap Python 3
{% raw %}
```bash
ansible-playbook -k -i inventory/ansible/inventory.ini playbooks/python/bootstrap_python3.yml -u ansible -l dev-0
```
{% endraw %}

### Join Active Directory Domain
{% raw %}
```bash
ansible-playbook -k -i inventory/ansible/inventory.ini playbooks/ad/join_domain.yml -u ansible -l dev-0
```
{% endraw %}

> ⚠️ **WARNING**  
> This playbook reboots WSL.  
> After reboot:  
> - Start WSL manually (`wsl -d Ubuntu-26.04 ~`) so `sshd` starts back up *(mirrored networking and Windows firewall rules persist automatically without reconfiguring port forwarding)*.

### Prep Ansible Node
{% raw %}
```bash
ansible-playbook -k -i inventory/ansible/inventory.ini playbooks/ansible/prep_ansible_node.yml -u ansible -l dev-0
```
{% endraw %}

### Deploy Ansible
{% raw %}
```bash
ansible-playbook -k -i inventory/ansible/inventory.ini playbooks/ansible/deploy_ansible.yml -u ansible -l dev-0
```
{% endraw %}

---

## 🔍 Verify Ansible Installation

### Steps
- Activate Python environment:

  ```bash
  source /opt/python3.12/bin/activate
  ```

- Check version:

  ```bash
  ansible --version
  ```

### Expected Output (Example)
{% raw %}
```text
ansible [core 2.19.5]
ansible python module location = /opt/python_3.12/lib/python3.12/site-packages/ansible
python version = 3.12.3
...
```
{% endraw %}

---

## 📁 Working With Repositories

### Option A — Use Windows Repo
{% raw %}
```bash
cd /mnt/c/Users/<username>/GitHub/<repo>
```
{% endraw %}

### Option B — Clone Into WSL (Recommended)
{% raw %}
```bash
git clone https://github.com/<your-repo> ~/projects/<repo>
```
{% endraw %}

**Benefits**

- Faster filesystem performance  
- Avoids CRLF line-ending issues  
- Avoids world-writable `/mnt/c/` permission warnings where Ansible ignores `ansible.cfg`  
- Cleaner environment separation  

---

## 🖥️ VS Code Integration (WSL)

### Steps
- Install **WSL** extension in VS Code  
- Open repo  
- Open **Remote Explorer → WSL Targets**  
- Select `Ubuntu-26.04`  
- Click **Open Folder**  

VS Code now uses:

- WSL Python interpreter  
- WSL Ansible extension  
- WSL linting and execution  

---

## 🩺 Troubleshooting Quick Reference

- **`localhost` SSH works, but `<windows_ip>` resets:** Verify `hostAddressLoopback=true` is placed under `[experimental]` (not `[wsl2]`) in `%USERPROFILE%\.wslconfig`, then run `wsl --shutdown`.
- **Pi-hole returns `SERVFAIL` on short hostnames:** Pi-hole blocks non-FQDN queries by default. Ensure `search <local_domain>` is set in `/etc/resolv.conf` and remove external fallback nameservers (`1.1.1.1`) so Linux does not fall back to public DNS for LAN hosts.
- **Reset forgotten WSL password:** Run `wsl -u root` in PowerShell, then run `passwd ansible`.
- **Fix file ownership after changing a GID:** Run `sudo find / -xdev -gid <old_gid> -exec chgrp -h ansible {} +`.

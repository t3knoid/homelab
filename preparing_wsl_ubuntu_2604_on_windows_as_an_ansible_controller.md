---
title: "Preparing WSL Ubuntu 26.04 on Windows as an Ansible Controller"
---

# Preparing WSL Ubuntu 26.04 on Windows as an Ansible Controller

**Objective:** Provision a persistent WSL 2 Ubuntu 26.04 instance on Windows 11 to act as an Ansible control node, configure mirrored networking and host loopback, configure static local DNS (Pi-hole) with FQDN search domains, enable inbound SSH on port 22, standardize the `ansible` user/group with passwordless `sudo`, and set up the Ansible workspace.  
**Prerequisites:** Windows 11 (22H2 or newer) with WSL 2 enabled and Administrator access in PowerShell.

---

## Phase 1: Base Installation & Windows Networking

### 1.1 Install Ubuntu 26.04 on WSL 2

Run in **PowerShell (Administrator)**:

{% raw %}
```powershell
wsl --install -d Ubuntu-26.04
```
{% endraw %}

*(If `Ubuntu-26.04` is not yet listed under `wsl --list --online`, run `wsl --install -d Ubuntu` and upgrade inside the distro.)*

On first launch, Ubuntu prompts you to create a default UNIX username and password. Enter **`ansible`** so the controller uses the same account name as your Ansible-managed VMs (consistent `remote_user`, sudoers rule, and SSH keys). This user is created with a home directory and bash shell and becomes the default WSL user.

> ❗ **IMPORTANT**  
> Ubuntu also creates a personal **group** named `ansible` (typically GID 1000) for this user. This runbook uses that same `ansible` group for passwordless `sudo` — see Phase 3 for how to standardize its GID.

*(The rest of this runbook uses `ansible` as both the username and the management group name. If you chose a different username, substitute it wherever `ansible` appears as a user.)*

Verify WSL 2 is active:

{% raw %}
```powershell
wsl -l -v
```
{% endraw %}

### 1.2 Enable Mirrored Networking & Host Loopback
Allow WSL to share the Windows host's network stack directly and permit host loopback connections via your Windows LAN IP. *(Note: `networkingMode` belongs under `[wsl2]`, while `hostAddressLoopback=true` must be placed under `[experimental]` to avoid `Unknown key 'wsl2.hostAddressLoopback'` warnings.)*

Run in **PowerShell**:

{% raw %}
```powershell
Set-Content -Path "$env:USERPROFILE\.wslconfig" -Value "[wsl2]`nnetworkingMode=mirrored`n`n[experimental]`nhostAddressLoopback=true"
```
{% endraw %}

*(This overwrites any existing `.wslconfig`. If you already have one, add the two settings to it manually instead.)*

### 1.3 Free Port 22 & Allow It Through the Hyper-V Firewall

Disable Windows' built-in OpenSSH Server so WSL Ubuntu 26.04 can use port 22 exclusively, then allow inbound TCP port 22 through the Hyper-V firewall, which filters inbound traffic to WSL in mirrored mode.

Run in **PowerShell (Administrator)**:

{% raw %}
```powershell
# Disable Windows built-in SSH server to free port 22
Stop-Service sshd -Force -ErrorAction SilentlyContinue
Set-Service -Name sshd -StartupType Disabled -ErrorAction SilentlyContinue

# Allow inbound TCP port 22 through the Hyper-V firewall (WSL VMCreatorId)
New-NetFirewallHyperVRule -Name "WSL-SSH-22" -DisplayName "WSL SSH Port 22" -Direction Inbound -VMCreatorId "{40E0AC32-46A5-438A-A0B2-2B479E8F2E90}" -Protocol TCP -LocalPorts 22 -Action Allow
```
{% endraw %}

*(Optional: If inbound SSH from other machines is still blocked after Phase 4, also add a Windows Defender Firewall rule, scoped to private networks so port 22 is not exposed on public Wi-Fi:)*

{% raw %}
```powershell
New-NetFirewallRule -DisplayName "Allow Inbound SSH Port 22 (WSL)" -Direction Inbound -LocalPort 22 -Protocol TCP -Action Allow -Profile Private
```
{% endraw %}

### 1.4 Optional: Enable Docker Desktop Integration

If you use Docker Desktop on Windows alongside your Ansible controller:

1. Open **Docker Desktop > Settings > Resources > WSL Integration**.
2. Toggle on **Ubuntu-26.04** and click **Apply & restart**.

---

## Phase 2: Hostname & Local DNS (Pi-hole) Configuration

### 2.1 Configure `/etc/wsl.conf`

Set a persistent hostname and default user, keep systemd enabled, and disable auto-generation of `/etc/hosts` and `/etc/resolv.conf` so WSL does not overwrite custom network settings on reboot. *(Ensure all network keys sit strictly under `[network]`.)*

> ⚠️ **Do not drop `[boot] systemd=true`.** The command below replaces the entire file. WSL only starts systemd when this setting is present, and without systemd, `systemctl` and the SSH service will not work after the restart in Phase 4.

First, check what your image already ships and carry over any other settings you want to keep:

{% raw %}
```bash
cat /etc/wsl.conf
```
{% endraw %}

Then run inside **WSL Ubuntu** (replace `<custom-hostname>`):

{% raw %}
```bash
sudo tee /etc/wsl.conf > /dev/null << 'EOF'
[boot]
systemd=true

[network]
hostname = <custom-hostname>
generateHosts = false
generateResolvConf = false

[user]
default = ansible
EOF
```
{% endraw %}

### 2.2 Configure Static Local DNS & Search Domain (`/etc/resolv.conf`)

Point WSL directly to your local Pi-hole DNS server and set a `search` domain so short hostnames (like `ansible-0`) automatically append your local FQDN suffix instead of being sent to public DNS servers that return `NXDOMAIN`.

Replace `<dns_server_ip>` (e.g., `192.168.20.253`) and `<local_domain>` (e.g., `home.arpa` or `lan`):

{% raw %}
```bash
sudo chattr -i /etc/resolv.conf 2>/dev/null || true
sudo rm -f /etc/resolv.conf
sudo tee /etc/resolv.conf > /dev/null << 'EOF'
search <local_domain>
nameserver <dns_server_ip>
EOF
sudo chattr +i /etc/resolv.conf
```
{% endraw %}

### 2.3 Update `/etc/hosts`

Prevent `sudo` from throwing host resolution warnings by mapping your custom hostname to `127.0.1.1`:

{% raw %}
```bash
sudo tee /etc/hosts > /dev/null << 'EOF'
127.0.0.1 localhost
127.0.1.1 <custom-hostname>
EOF
```
{% endraw %}

---

## Phase 3: Group GID and Passwordless Sudo Setup

*(Replace `<new_gid>` with your standardized GID for the `ansible` group, the same GID you use on your Ansible-managed VMs.)*

Because the `ansible` user was created at first launch (step 1.1), Ubuntu already created a personal `ansible` group as the user's **primary group** with a default GID (typically 1000). The steps below change that GID, fix file ownership, and grant the group passwordless `sudo`.

> ⚠️ **Run Phase 3 as `root`, not as the `ansible` user.** Changing the primary group of a logged-in user can leave running processes with the old GID. Open a new **PowerShell** window and run:
>
> ```powershell
> wsl --terminate Ubuntu-26.04
> wsl -d Ubuntu-26.04 -u root
> ```
>
> All commands below run in that root shell, so they don't need `sudo`.

### 3.1 Standardize the `ansible` Group GID

Note the current GID and confirm the new one is free (no output means it is available):

{% raw %}
```bash
getent group ansible        # e.g. ansible:x:1000:
getent group <new_gid>      # should return nothing
```
{% endraw %}

Change the group's GID:

{% raw %}
```bash
groupmod -g <new_gid> ansible
```
{% endraw %}

Re-own files that still carry the old GID (replace `<old_gid>` with the value from `getent` above, typically `1000`):

{% raw %}
```bash
find / -xdev -gid <old_gid> -exec chgrp -h ansible {} +
```
{% endraw %}

Verify:

{% raw %}
```bash
id ansible                  # gid=<new_gid>(ansible)
ls -ld /home/ansible        # group shows as ansible
```
{% endraw %}

*(Skip this step if you don't standardize GIDs across your hosts.)*

### 3.2 Confirm Group Membership

`ansible` is already the user's primary group, so no `usermod -aG` is needed. Confirm with:

{% raw %}
```bash
id ansible
```
{% endraw %}

*(Only if you need an additional user beyond `ansible`:)*

{% raw %}
```bash
# Create a new user with home directory and bash shell, in the ansible group
useradd -m -s /bin/bash <other_username>
passwd <other_username>
usermod -aG ansible <other_username>

# Repair an existing user that is missing a home directory or bash shell
mkhomedir_helper <other_username>
usermod -s /bin/bash <other_username>
```
{% endraw %}

### 3.3 Configure Group-Based Passwordless Sudo

{% raw %}
```bash
echo "%ansible ALL=(ALL:ALL) NOPASSWD: ALL" > /etc/sudoers.d/ansible-nopasswd
chmod 0440 /etc/sudoers.d/ansible-nopasswd
visudo -c
```
{% endraw %}

**Expected Output:** `/etc/sudoers.d/ansible-nopasswd: parsed OK`

*(Keep this root shell open until `visudo -c` passes. Then type `exit`. The `ansible` user picks up the new GID and sudo rule at its next login, after the WSL restart in step 4.3.)*

---

## Phase 4: Inbound SSH Server & Shell Standardization

### 4.1 Install OpenSSH Server on Port 22

Configure `sshd` inside WSL Ubuntu 26.04 so you can SSH into your controller from Windows Terminal, VS Code, or other machines on your network.

Ubuntu uses systemd socket activation for SSH by default: `ssh.socket` listens on port 22 and starts `sshd` only when a connection arrives. The steps below switch to running `sshd` as a normal, always-on service, which is simpler to troubleshoot and means `ss` shows `sshd` itself listening on port 22.

{% raw %}
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y openssh-server

sudo ssh-keygen -A
sudo tee /etc/ssh/sshd_config.d/wsl-custom.conf > /dev/null << 'EOF'
Port 22
PasswordAuthentication yes
EOF

# Run sshd as a standard service instead of using socket activation
sudo systemctl disable --now ssh.socket
sudo systemctl enable --now ssh.service
```
{% endraw %}

> ⚠️ **Security:** `PasswordAuthentication yes` is only needed until your SSH keys are in place. Once you can log in with a key (see step 5.3), set it to `no` and run `sudo systemctl restart ssh`.

### 4.2 Fix `~/.bashrc` Execution and Starting Directory

Ensure login shells load `~/.bashrc` and prevent WSL from dropping into `/mnt/c/WINDOWS/system32`:

{% raw %}
```bash
cp -n /etc/skel/.profile /etc/skel/.bashrc ~/

cat << 'EOF' >> ~/.bashrc

# Redirect to Linux home if launched from Windows system directories
if [| "$PWD" == "/mnt/c/Users/"* ]("$pwd"_==_"/mnt/c/windows/system32".md); then
    cd ~
fi
EOF
```
{% endraw %}

*(Optional: In **Windows Terminal > Settings > Ubuntu-26.04 Profile > Starting directory**, uncheck **Use parent process directory** and set the path to `~`.)*

### 4.3 Reboot WSL to Apply System Changes

Run in **PowerShell**:

{% raw %}
```powershell
wsl --shutdown
wsl ~ -d Ubuntu-26.04
```
{% endraw %}

Verify inside Ubuntu:

* `ps -p 1 -o comm=` returns `systemd`
* `hostname` returns `<custom-hostname>`
* `nslookup <target_host>` resolves via Pi-hole using your `search` domain
* `sudo ss -tlnp | grep :22` confirms `sshd` is listening on port 22
* `id` shows `gid=<new_gid>(ansible)` for the `ansible` user
* `sudo whoami` returns `root` without prompting for a password

Verify from Windows:

* `ssh ansible@127.0.0.1` and `ssh ansible@<windows_ip>` both connect cleanly

---

## Phase 5: Ansible Controller Installation & Workspace Setup

### 5.1 Install Ansible in Ubuntu 26.04

Choose either the system package install or an isolated Python virtual environment:

**Option A: System-Wide Install via APT**

{% raw %}
```bash
sudo apt update
sudo apt install -y ansible sshpass git python3-pip
```
{% endraw %}

**Option B: Isolated Install via Python `venv` (Recommended for version control)**

{% raw %}
```bash
sudo apt update
sudo apt install -y python3-venv python3-pip sshpass git
python3 -m venv ~/ansible-venv
source ~/ansible-venv/bin/activate
pip install ansible
```
{% endraw %}

*(Optional: Add `source ~/ansible-venv/bin/activate` to `~/.bashrc` to activate it automatically on login.)*

Verify the installation:

{% raw %}
```bash
ansible --version
```
{% endraw %}

### 5.2 Create the Ansible Project Directory on the Linux Filesystem

Always store Ansible playbooks and `ansible.cfg` inside your Linux home directory (`~/`), **never** on `/mnt/c/`:

{% raw %}
```bash
mkdir -p ~/ansible-project && cd ~/ansible-project
```
{% endraw %}

*(Files on `/mnt/c/` appear world-writable by default in WSL, which causes Ansible to ignore `ansible.cfg` for security reasons. Windows mounts are also much slower than the Linux filesystem.)*

### 5.3 Generate Controller SSH Keys and Distribute to Managed Nodes

1. **Generate an ED25519 SSH key pair** on your WSL controller:
   ```bash
   ssh-keygen -t ed25519 -C "ansible@<custom-hostname>"
   ```
2. **Copy the public key** to your target servers (using short hostnames or FQDNs resolved via Pi-hole):
   ```bash
   ssh-copy-id <target_user>@<target_hostname>
   ```
   *(`ssh-copy-id` logs in with a password, so each target must allow password authentication at least until the key is copied.)*

### 5.4 Create Baseline `ansible.cfg` and `inventory.ini`

1. **Create `~/ansible-project/ansible.cfg`:**
   ```bash
   cat << 'EOF' > ~/ansible-project/ansible.cfg
   [defaults]
   inventory = ./inventory.ini
   host_key_checking = False
   remote_user = <target_user>
   private_key_file = ~/.ssh/id_ed25519
   EOF
   ```

   > ⚠️ **Security:** `host_key_checking = False` is convenient in a lab but disables protection against man-in-the-middle attacks. For anything beyond a home lab, remove this line and accept each host's key once (for example, by connecting with `ssh` first).

2. **Create `~/ansible-project/inventory.ini`:**

   ```bash
   cat << 'EOF' > ~/ansible-project/inventory.ini
   [managed_nodes]
   ansible-0
   EOF
   ```

3. **Test connectivity to your managed nodes:**

   ```bash
   cd ~/ansible-project
   ansible all -m ping
   ```

   **Expected Output:** `"ping": "pong"`

---

## Troubleshooting Quick Reference

* **`systemctl` fails or SSH does not start after `wsl --shutdown`:** systemd is not running. Check `/etc/wsl.conf` contains `[boot]` with `systemd=true`, then run `wsl --shutdown` and relaunch.
* **`localhost` SSH works, but `<windows_ip>` resets:** Ensure `hostAddressLoopback=true` is placed under `[experimental]` (not `[wsl2]`) in `%USERPROFILE%\.wslconfig`, then run `wsl --shutdown`.
* **Short hostnames fail to resolve or resolve to public addresses:** Add `search <local_domain>` to `/etc/resolv.conf` and remove external fallback nameservers (such as `1.1.1.1`) so Linux does not send LAN lookups to public DNS. If Pi-hole's **Never forward non-FQDN queries** option (`dns.domainNeeded`) is enabled, plain names without a domain will never be forwarded upstream, so the search domain is required.
* **Ansible ignores `ansible.cfg`:** Confirm your project directory is inside `~/ansible-project` (Linux filesystem) and not `/mnt/c/...`.
* **Reset forgotten WSL password:** Run `wsl -u root` in PowerShell, then run `passwd ansible`.
* **Fix file ownership after changing a GID:** Run `sudo find / -xdev -gid <old_gid> -exec chgrp -h ansible {} +` (see step 3.1).

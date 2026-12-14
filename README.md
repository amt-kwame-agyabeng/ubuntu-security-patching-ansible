# Ubuntu 24.04 Security Patching with Ansible

Automated, safety-first security patching for Ubuntu 24.04 LTS (Noble) systems.

The playbook applies Ubuntu security updates by default, runs pre-update safety checks, supports optional package-version hotfixes, controls reboots, verifies the system after patching, and generates a timestamped report for every run.

---

## Table of Contents

1. [Overview](#1-overview)
2. [Project Structure](#2-project-structure)
3. [Features](#3-features)
4. [Requirements](#4-requirements)
5. [Installation](#5-installation)
6. [Target VM and SSH Configuration](#6-target-vm-and-ssh-configuration)
7. [Configuration](#7-configuration)
8. [Running the Playbook](#8-running-the-playbook)
9. [Update Policies](#9-update-policies)
10. [Safety Checks and Reboot Policy](#10-safety-checks-and-reboot-policy)
11. [Reports](#11-reports)
12. [Validation and Testing](#12-validation-and-testing)
13. [Idempotency](#13-idempotency)
14. [Rollback and Recovery](#14-rollback-and-recovery)
15. [Troubleshooting](#15-troubleshooting)
16. [Evidence](#16-evidence)
17. [Security and Internal Use](#17-security-and-internal-use)
18. [Author and Repository](#18-author-and-repository)

---

## 1. Overview

This project was developed and tested using:

| Component | Version / Detail |
|---|---|
| Host OS | Windows 11 |
| Control environment | WSL2 Ubuntu 24.04 |
| Target | Multipass VM running Ubuntu 24.04.5 LTS |
| Ansible | Ansible Core 2.16.3 |

---

## 2. Project Structure

```text
ubuntu-security-patching-ansible/
├── .github/
│   └── workflows/
│       └── ansible-lint.yml
├── ansible.cfg
├── group_vars/
│   └── patch_targets.yml
├── inventory/
│   └── hosts.ini
├── playbooks/
│   └── security-patch.yml
├── reports/
│   └── timestamped patch reports
├── evidence/
│   ├── check-mode-diff.txt
│   ├── hotfix-test.txt
│   └── reboot-enabled-test.txt
├── screenshots/
│   ├── 01-vm-running.png
│   ├── 02-pending-updates.png
│   ├── 03-ansible-ping-success.png
│   ├── 04-ansible-sudo-verification.png
│   ├── 05-successful-patching-run.png
│   ├── 06-patching-report.png
│   ├── 07-apt-lock-timeout.png
│   └── 08-reboot-disabled.png
├── requirements.txt
└── README.md


```

---

## 3. Features

- Supports Ubuntu 24.04 LTS (Noble).
- Applies security updates from `Ubuntu:noble-security` by default.
- Keeps full distribution upgrades disabled unless explicitly enabled.
- Supports optional package hotfixes using exact versions.
- Checks available root filesystem space before patching.
- Waits for active APT and dpkg processes, with a configurable timeout.
- Captures installed package versions before and after patching.
- Reboots only when the reboot-required marker exists **and** rebooting is enabled.
- Verifies the target remains responsive and that APT package dependencies are healthy.
- Generates a timestamped report for each successful run.
- Supports rolling execution through Ansible's `serial` setting.

---

## 4. Requirements

**On the Ansible control machine:**

- WSL2 with Ubuntu 24.04, or another supported Linux environment
- Python 3
- Ansible Core
- Ansible Lint
- Yamllint
- SSH access to the Ubuntu target

**On the target:**

- Ubuntu 24.04 LTS (Noble)
- An account with sudo privileges

---

## 5. Installation

Clone the repository:

```bash
git clone https://github.com/amt-kwame-agyabeng/ubuntu-security-patching-ansible.git
cd ubuntu-security-patching-ansible
```

Create and activate a Python virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install the pinned dependencies:

```bash
pip install -r requirements.txt
```

`requirements.txt` pins the following versions:

```text
ansible-core==2.16.3
ansible-lint==24.2.0
yamllint==1.35.1
```

---

## 6. Target VM and SSH Configuration

The development target is a Multipass VM named `ansible-patch-target`, running Ubuntu 24.04.5 LTS.

### Inventory

The inventory lives in `inventory/hosts.ini`:

```ini
[patch_targets]
ansible-patch-target ansible_host=172.18.48.1 ansible_port=2222 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/ansible_patch_vm

[patch_targets:vars]
ansible_become=true
```

The SSH private key is stored **outside** the repository at `~/.ssh/ansible_patch_vm`.

> **Warning:** Never commit private keys, passwords, or other credentials.

### Windows-to-WSL SSH forwarding

In a Windows PowerShell terminal **running as Administrator**, configure a port-forwarding rule that forwards port `2222` to the current Multipass VM address.

Find the current VM address:

```powershell
multipass list
```

Update the forwarding rule, replacing `VM_IP` with the current VM IP:

```powershell
netsh interface portproxy delete v4tov4 listenaddress=0.0.0.0 listenport=2222

netsh interface portproxy add v4tov4 listenaddress=0.0.0.0 listenport=2222 connectaddress=VM_IP connectport=22
```

> **Note:** The Multipass VM IP may change after a restart. Update the forwarding rule whenever it does.

### WSL Ansible configuration

Because the project is stored under `/mnt/c`, Ansible may ignore its project configuration due to Windows-mounted directory permissions. From the project root in WSL, run:

```bash
export ANSIBLE_CONFIG="$PWD/ansible.cfg"
```

This must be set in each new terminal session unless configured persistently.

### Test connectivity

```bash
ansible -i inventory/hosts.ini patch_targets -m ping
```

Expected result:

```json
ansible-patch-target | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

---

## 7. Configuration

All main variables are maintained in `group_vars/patch_targets.yml`.

| Variable | Default | Purpose |
|---|---|---|
| `security_only` | `true` | Restricts normal updates to security updates |
| `allow_full_upgrade` | `false` | Controls whether full distribution upgrades are permitted |
| `security_origin` | `Ubuntu:noble-security` | Security update origin |
| `hotfix_packages` | `[]` | Optional exact-version package installations |
| `min_free_space_mb` | `1024` | Minimum free root filesystem space (MB) |
| `apt_lock_timeout` | `300` | Maximum wait for package manager activity (seconds) |
| `patch_serial` | `1` | Number of hosts processed at a time |
| `reboot_if_required` | `false` | Enables or disables automatic reboot |
| `reboot_timeout` | `600` | Maximum reboot wait time (seconds) |
| `report_directory` | `{{ playbook_dir }}/../reports` | Local report destination |

---

## 8. Running the Playbook

Activate the virtual environment, move to the repository root, and set the Ansible configuration:

```bash
cd /path/to/ubuntu-security-patching-ansible
source .venv/bin/activate
export ANSIBLE_CONFIG="$PWD/ansible.cfg"
```

Run the patching playbook:

```bash
ansible-playbook -i inventory/hosts.ini playbooks/security-patch.yml
```

### What the playbook does

1. Gathers target facts.
2. Confirms that the target is Ubuntu 24.04 Noble.
3. Validates the update policy and hotfix configuration.
4. Checks available root filesystem space.
5. Waits for active APT or dpkg processes.
6. Captures installed package versions.
7. Refreshes APT package metadata.
8. Installs a temporary security-only APT policy.
9. Applies the selected updates and optional hotfixes.
10. Verifies that no security updates remain pending.
11. Removes the temporary APT policy.
12. Captures package versions after patching.
13. Checks whether a reboot is required.
14. Reboots only when enabled and required.
15. Verifies target responsiveness and package dependencies.
16. Writes a timestamped report.

The temporary APT policy restricts unattended upgrades to the configured security origin. It is removed after the update block, **including when an update or verification task fails**.

---

## 9. Update Policies

### Default: security-only updates

```yaml
security_only: true
allow_full_upgrade: false
security_origin: "Ubuntu:noble-security"
```

This is the recommended operating mode. It restricts normal patching to Ubuntu security updates.

### Optional: full upgrade

Full upgrades are disabled by default. To explicitly request a full distribution upgrade, override both policy variables:

```bash
ansible-playbook -i inventory/hosts.ini playbooks/security-patch.yml \
  -e "security_only=false allow_full_upgrade=true"
```

> **Caution:** Only use this mode when a full upgrade is intentionally approved.

### Optional: package hotfixes

Hotfixes are specified using exact package versions:

```yaml
hotfix_packages:
  - name: openssl
    version: "3.0.13-0ubuntu3.18"
```

The version must be available from the configured APT repositories. The playbook installs the requested version using Ansible's `apt` module. Restore `hotfix_packages: []` when no hotfix is required.

---

## 10. Safety Checks and Reboot Policy

### APT and dpkg process checks

Before updating, the playbook checks for active processes named:

- `apt`
- `apt-get`
- `dpkg`
- `unattended-upgrade`

It waits up to `apt_lock_timeout` seconds. If the timeout expires, the playbook **fails before applying any updates**.

To test with a shorter timeout:

```bash
ansible-playbook -i inventory/hosts.ini playbooks/security-patch.yml \
  -e apt_lock_timeout=10
```

### Reboot handling

Automatic reboot is disabled by default:

```yaml
reboot_if_required: false
```

The playbook checks for the marker file `/var/run/reboot-required`:

| Marker present | `reboot_if_required` | Result |
|---|---|---|
| No | any | No reboot needed |
| Yes | `false` | Records `pending - reboot disabled` |
| Yes | `true` | Reboots the target and waits for it to reconnect |

Enable rebooting only when the maintenance window permits it:

```bash
ansible-playbook -i inventory/hosts.ini playbooks/security-patch.yml \
  -e reboot_if_required=true
```

---

## 11. Reports

Each successful run generates a timestamped report in `reports/`.

Each report includes:

- Target hostname
- Execution date and time
- Operating system version
- Selected update policy
- Package version changes
- Reboot status
- Security verification output

Example:

```text
Ubuntu Security Patching Report
=================================
Host: ansible-patch-target
Date: 2026-12-11T12:21:17Z
OS: Ubuntu 24.04
Update policy: security-only

Package version changes:
[]

Reboot status: pending - reboot disabled
```

The package version changes list records newly installed packages and packages whose versions changed during the run.

> **Note:** A new report is created on every successful run, so the playbook may show changed tasks even when no package upgrades were necessary.

---

## 12. Validation and Testing

Run these checks from the repository root:

```bash
yamllint playbooks/security-patch.yml group_vars/patch_targets.yml

ansible-lint playbooks/security-patch.yml

ansible-playbook -i inventory/hosts.ini \
  playbooks/security-patch.yml --syntax-check
```

The project was validated successfully with:

- [x] Yamllint
- [x] Ansible Lint
- [x] Ansible playbook syntax check
- [x] Ansible connectivity test
- [x] Ubuntu version validation
- [x] Security-only patch execution
- [x] Package-version hotfix test
- [x] APT lock timeout failure test
- [x] Reboot-disabled test
- [x] Post-patching `apt-get check`
- [x] Ansible check mode (`--check --diff`)
- [x] Exact-version hotfix functional test
- [ ] Reboot-enabled test (reboot initiated; automatic reconnection timed out due to Multipass IP change)

### APT lock timeout test

A simulated process named `apt` was created on the target to exercise the timeout logic. The playbook was then run with:

```bash
ansible-playbook -i inventory/hosts.ini \
  playbooks/security-patch.yml -e apt_lock_timeout=10
```

Expected result:

```text
Timed out waiting for apt/dpkg processes.
```

The test confirmed that the playbook stopped before applying updates. The simulated process was removed afterwards, and `apt-get check` completed successfully.

### Reboot-disabled test

Create a temporary reboot marker:

```bash
ansible -i inventory/hosts.ini patch_targets -b -m file \
  -a 'path=/var/run/reboot-required state=touch'
```

Run the playbook with `reboot_if_required: false`. Expected behavior:

- The reboot-required check succeeds.
- The reboot task is skipped.
- The wait-for-reboot task is skipped.
- The target remains responsive.
- The playbook completes successfully.

Then remove the marker:

```bash
ansible -i inventory/hosts.ini patch_targets -b -m file \
  -a 'path=/var/run/reboot-required state=absent'
```

The marker's absence was verified after the test. Supporting evidence is in the `screenshots/` directory.

---

### Reboot-enabled test

A controlled reboot test was performed by creating a temporary `/var/run/reboot-required` marker and running the playbook with `reboot_if_required=true`.

```bash
ansible-playbook -i inventory/hosts.ini playbooks/security-patch.yml \
  -e reboot_if_required=true
```

**Observed results:**

- Ansible detected the reboot-required marker.
- The reboot task initiated a reboot successfully (`rebooted: true`).
- The reboot module timed out while checking the target's new boot time after 600 seconds.
- The Multipass VM restarted and received a new IP address (`172.20.26.193` instead of `172.20.21.97`).
- The Windows port-forwarding rule still pointed to the old IP, preventing Ansible from reconnecting automatically.
- The port-forwarding rule was updated to the new IP.
- SSH and Ansible connectivity were subsequently restored, and the target responded successfully to an Ansible ping.

**Result:** The reboot was initiated and the VM recovered, but the complete automated reboot-and-reconnection workflow did not pass. This is a limitation of the current Multipass/Windows networking setup, not evidence of a successful end-to-end reboot test.

The test used a simulated reboot-required marker; it did not represent a reboot triggered by an actual kernel update.

Supporting execution output is stored in `evidence/reboot-enabled-test.txt`.

---

## 13. Idempotency

Package management operations are idempotent: running the playbook again does not reinstall packages that are already at the requested versions.

However, the playbook also creates and removes a temporary APT policy file and writes a new timestamped report on every successful run. These tasks can report `changed` even when no package versions change.

Evaluate idempotency primarily by **package state and package version changes**, rather than expecting every task to report `ok`.

---

## 14. Rollback and Recovery

> **Important:** This playbook does **not** automatically reverse package upgrades.

Before applying updates to important systems:

1. Take a VM snapshot or a suitable system backup.
2. Back up application data and configuration files.
3. Record current package versions.
4. Confirm that the target can be recovered if an update causes problems.

If a previous package version is still available in the configured repositories, an administrator can reinstall it explicitly:

```bash
sudo apt-get install package-name=previous-version
```

Replace the placeholders with the actual package name and version.

To prevent an affected package from being upgraded again, use an APT hold:

```bash
sudo apt-mark hold package-name
```

To remove the hold:

```bash
sudo apt-mark unhold package-name
```

> **Note:** Package downgrades are not always safe or available. Kernel, database, and application changes may require restoring a known-good snapshot or backup instead.

---

## 15. Troubleshooting

### Ansible cannot connect to the target

Check that the Multipass VM is running:

```powershell
multipass list
```

If its IP has changed, update the Windows port-forwarding rule described in [Section 6](#6-target-vm-and-ssh-configuration), then test again:

```bash
ansible -i inventory/hosts.ini patch_targets -m ping
```

### Ansible ignores `ansible.cfg`

From the project root, run:

```bash
export ANSIBLE_CONFIG="$PWD/ansible.cfg"
```

### APT lock timeout

Check for active package manager processes on the target:

```bash
ansible -i inventory/hosts.ini patch_targets -b -m shell \
  -a 'pgrep -a -x apt; pgrep -a -x apt-get; pgrep -a -x dpkg'
```

Allow legitimate package operations to finish before retrying. Do not terminate a real package manager operation without first understanding its state.

### Insufficient disk space

Check root filesystem usage:

```bash
ansible -i inventory/hosts.ini patch_targets -b -m shell \
  -a 'df -h /'
```

Free sufficient space before retrying the playbook.

---

## 16. Evidence

The `screenshots/` directory contains the evidence for each stage of the project.

### Ubuntu Target VM Running

![Ubuntu Target VM Running](screenshots/01-vm-running.png)

### Pending Package Updates Before Patching

![Pending Package Updates Before Patching](screenshots/02-pending-updates.png)

### Ansible Connectivity

![Ansible Connectivity](screenshots/03-ansible-ping-success.png)

### Privilege Escalation Verification

![Privilege Escalation Verification](screenshots/04-ansible-sudo-verification.png)

### Successful Patching Run

![Successful Patching Run](screenshots/05-successful-patching-run.png)

### Generated Patching Report

![Generated Patching Report](screenshots/06-patching-report.png)

### APT Lock Timeout Handling

![APT Lock Timeout Handling](screenshots/07-apt-lock-timeout.png)

### Reboot Skipped When Disabled

![Reboot Skipped When Disabled](screenshots/08-reboot-disabled.png)

### Automated Test Logs

The `evidence/` directory contains command output from additional validation tests:

- `check-mode-diff.txt` — Ansible check-mode and diff execution.
- `hotfix-test.txt` — Exact-version hotfix functional test.
- `reboot-enabled-test.txt` — Reboot-enabled test, including the reconnection timeout and recovery details.

---

## 17. Security and Internal Use

This project is intended for controlled infrastructure patching and for internal lab or operational use.

Review the package update policy, target inventory, reboot settings, and backup strategy before using it in production.

The repository does not contain SSH private keys or passwords. Credentials must remain outside version control.

---

## 18. Author and Repository

GitHub repository: <https://github.com/amt-kwame-agyabeng/ubuntu-security-patching-ansible>

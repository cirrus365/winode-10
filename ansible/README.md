# Ansible provisioning for winode (Windows 10 Enterprise LTSC)

One playbook that drives the repo's `install-windows.sh` through the Linode
API: it uploads the script as a private StackScript, creates the Linode,
waits out the fully unattended install, verifies the box over WinRM, and
cleans up the temporary install resources.

```
$ ansible-playbook -i inventory.ini winode.yml
...
TASK [Winode ready] ...
  * Windows 10 Enterprise LTSC winode is up.
  * RDP   : 203.0.113.10:3389  (Administrator)
  * WinRM : 203.0.113.10:5985  (basic auth - for Ansible)
```

## Control node setup

```bash
pip install linode_api4 pywinrm
ansible-galaxy collection install -r requirements.yml
cp vars.example.yml vars.yml
$EDITOR vars.yml
# recommended: ansible-vault encrypt vars.yml
```

## Variables that matter

| Var | Notes |
|---|---|
| `linode_api_token` | Needs write access to Linodes, Volumes, StackScripts (+ Firewalls if used). |
| `windows_password` | Also becomes the WinRM password. Windows complexity rules apply. |
| `windows_iso_url` | Direct URL to a **Windows 10 Enterprise LTSC 2021** ISO. Evaluation media (90-day trial) comes from the Microsoft Evaluation Center; the direct links rotate, so grab a fresh one. For licensed use, self-host your VLSC ISO and point this at it. |
| `linode_type` | `g6-standard-2` (4 GB) minimum sensible; Win10 wants 4 GB+ RAM. |
| `install_windows_version` | Leave as `ltsc21`. The same script still supports `2k22`/`w11`. |

## What the playbook does, step by step

1. **StackScript** - `install-windows.sh` (with the `ltsc21` additions) is
   published as a private StackScript; UDFs are filled from `vars.yml`.
2. **Instance** - Ubuntu 22.04 Linode is created with that StackScript, which
   runs unattended at first boot and self-drives through three rebooting
   stages (OS rsynced to a temp block volume, raw Windows disk carved,
   VirtIO-repacked ISO + `autounattend.xml` written, kexec cleanup).
3. **Waits** - the playbook polls the API until the raw disk exists
   (stages 1-2), then polls TCP 3389/5985 until Windows answers
   (stage 3 + setup, typically 25-45 minutes total).
4. **WinRM** - the LTSC unattend enables RDP *and* WinRM (basic auth on
   5985) during specialize/first-logon, so Ansible can immediately take
   over for post-config. Add your own tasks to the second play.
5. **Cleanup** - the StackScript's kexec cleanup already deletes the temp
   volume and the Ubuntu/BLOCK boot configs; the last play double-checks and
   removes anything left, then (optionally) the StackScript itself.

## Notes and caveats

- The playbook creates a **new** Linode each run; `linode_label` must be
  unique or delete the old one first.
- The API token is passed to the installer Linode (StackScript needs it to
  reshuffle disks/volumes mid-install). It only ever exists on the
  temporary Linux rootfs, which is deleted in stage 2 / at cleanup - never
  on the Windows disk.
- With `create_cloud_firewall: false` (default) RDP/WinRM are reachable
  from anywhere. Linode Cloud Firewalls restrict at the edge - the
  `firewall_inbound_rules` CIDRs are the right place to lock down to your IP.
- WinRM is HTTP + basic auth + unencrypted on purpose (no certs on a fresh
  box) so Ansible can connect minutes after first boot. Fine for
  bootstrapping behind a firewall allowlist; tighten afterwards if needed.
- If a run fails, watch the Linode in Cloud Manager via LISH (the installer
  shows errors there), then tear down and re-run. Win10 media notes:
  LTSC evaluation ISOs are 90-day trials; licensed installs need your own
  key/media per Microsoft's terms (see root README).
- Windows 10 Enterprise LTSC 2021 mainstream support ends January 12, 2027.

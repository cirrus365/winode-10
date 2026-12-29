# Ansible provisioning for winode (Windows 10 Enterprise LTSC on Linode)

`winode.yml` fully automates a Windows 10 Enterprise LTSC install on a Linode
from one command. The repo's `install-windows.sh` runs in a dedicated
**ansible mode**: it only does in-guest work (rsync the rootfs, VirtIO-repack
the ISO, write the install media), while the playbook drives the entire
Linode API - instance, temp volume, boot configs, disks, reboots and cleanup.

That split keeps the proven install mechanics from the upstream script and
adds two things the original StackScript flow can't do:

- **The ISO comes straight from your Mac** - no Microsoft download URLs, no
  self-hosting, no expiry.
- **The API token never enters the guest** - it stays in `vars.yml` on your
  control node and is only ever used by Ansible against the Linode API.

```
$ ansible-playbook -i inventory.ini winode.yml
...
TASK [Winode ready] ...
  * Windows 10 Enterprise LTSC winode is up.
  * RDP   : 203.0.113.10:3389  (Administrator)
  * WinRM : 203.0.113.10:5985  (basic auth - for Ansible)
  * Linode: 1234567
  * Next step: activate Windows with your license key.
```

## Requirements (control node)

- Ansible >= 2.16 (tested with 2.22) on macOS/Linux
- Python packages: `pip install linode_api4 pywinrm`
- Collections: `ansible-galaxy collection install -r requirements.yml`
  (`linode.cloud`, `ansible.windows`)
- SSH access to the new Linode: either a public key (recommended) or
  `sshpass` if you must use password auth

## Setup

```bash
cp vars.example.yml vars.yml
$EDITOR vars.yml
# recommended: ansible-vault encrypt vars.yml
```

`vars.yml` and `inventory.ini` are gitignored. If `inventory.ini` is missing
after a fresh clone, recreate it:

```ini
[all]
localhost ansible_connection=local
```

## Variables reference

| Var | Default | Notes |
|---|---|---|
| `linode_api_token` | - | Linode API v4 token with write access to **Linodes** and **Volumes** (and **Firewalls** if enabled). |
| `windows_password` | - | Windows Administrator password, 12+ chars, mixed classes (Windows enforces complexity). Also used as the WinRM password. |
| `local_iso_path` | - | Path to a **Windows 10 Enterprise LTSC x64 ISO on this machine** (~3.6-4.6 GB; LTSC 2019 or 2021 both work - the installer auto-detects the edition name). Evaluation media comes from the Microsoft Evaluation Center; VLSC media works too. Uploaded to the Linode once per deploy. |
| `windows_iso_url` | `""` | Fallback: if `local_iso_path` is empty, the installer downloads the ISO from this URL instead. |
| `install_windows_version` | `ltsc21` | Edition selector passed to the script. `2k22` / `w11` also work if you feed them a URL. |
| `autologin` | `true` | Auto-logon as Administrator after install. |
| `linode_label` | `winode-ltsc` | Must be unique per account; the playbook fails fast if it already exists. |
| `region` | `us-east` | Linode region. |
| `linode_type` | `g6-standard-2` | 2 vCPU / 4 GB / 80 GB. Windows 10 wants 4 GB+ RAM. |
| `install_image` | `linode/ubuntu22.04` | Installer base image (the script assumes Ubuntu 22.04). |
| `ssh_public_key_path` | auto-detect | Public key deployed to the Linode and used for installer SSH. Auto-detects `~/.ssh/id_ed25519.pub` / `~/.ssh/id_rsa.pub`; set explicitly if your keys have custom names. |
| `root_password` | generated | Throwaway Linux root password (auto-generated per run unless set). |
| `temp_volume_gb` | `30` | Size of the temporary install volume. |
| `create_cloud_firewall` | `false` | Create a Linode Cloud Firewall and attach it. |
| `firewall_inbound_rules` | see example | Firewall rules; replace `0.0.0.0/0` with your IP ranges! |
| `rdp_wait_timeout` | `5400` | Seconds to wait for RDP to answer. |
| `winrm_wait_timeout` | `1200` | Seconds to wait for WinRM after RDP. |
| `win_timezone` | `Pacific Standard Time` | Post-install time zone (WinRM play). |

## What a run does

| Phase | What happens | Time |
|---|---|---|
| Provision | Creates the Ubuntu 22.04 Linode and a 30 GB block volume attached to it. No StackScript. | ~1 min |
| Upload | `install-windows.sh` + your ISO are copied to `/root` over SSH. | 5-30 min (uplink-bound) |
| Stage 1 | `ansible-stage1` rsyncs the running rootfs onto the volume and drops a completion marker. | 2-5 min |
| Boot config | Playbook derives a `BLOCK` boot config from the image profile (grub2, sda=volume), reboots into it, verifies the marker over SSH. | 2-4 min |
| Disk surgery | Powers the Linode **off** (disk ops are only reliable powered off), deletes the image root/swap disks, creates a raw `Windows` disk at full plan size, attaches it as sdb, boots back into the BLOCK config and confirms `/dev/sdb`. | 3-6 min |
| Stage 3 | `ansible-stage3` installs wimtools/distrobuilder/WoeUSB, VirtIO-repacks your ISO (already local - no download), partitions the raw disk (8 GB NTFS media partition + empty target), writes the unattend. | 10-20 min |
| Windows boot | Playbook creates a `direct-disk` boot config and reboots into it. Unattended setup runs (RDP, WinRM and autologon enabled by the unattend). | 10-25 min |
| Verify | Waits for RDP (3389) then WinRM (5985), pings over WinRM, reports the edition, sets time zone. | 1-2 min |
| Cleanup | Detaches/deletes the temp volume, removes the leftover Ubuntu/BLOCK boot configs. Single-config Windows Linode remains. | ~1 min |

After the run, the second play of the playbook is where your own post-install
tasks go (hostname, activation, software). Commented examples are inline
(`win_hostname`, `win_reboot`, disabling autologon via `win_regedit`).

## Re-runs, resume and teardown

- Every run creates a **new** Linode; the playbook aborts early if
  `linode_label` already exists.
- **If a run fails after stage 1** (after the ISO upload and the first
  reboot), don't pay for the upload twice - resume the existing instance:

```bash
ansible-playbook resume.yml
```

  `resume.yml` finds the Linode by label, verifies the stage-1 marker and the
  uploaded ISO are present, and continues from disk surgery onward. If the
  interrupted run died earlier than that, resume.yml tells you to fall back
  to the full playbook.
- Remove everything a run created (Linode incl. disks/configs, the optional
  firewall, any detached `temp-<id>` volumes in the region):

```bash
ansible-playbook teardown.yml
```

## Troubleshooting

- **Watch it live**: LISH/GLISH in the Linode Cloud Manager shows the
  installer console; the Windows setup UI appears there on errors.
- **`No SSH key was found ...`** - the playbook auto-detects standard-named
  keys only. Set `ssh_public_key_path` (e.g. `~/.ssh/mykey.pub`) or install
  `sshpass` (macOS: `brew install hudochenkov/sshpass/sshpass`).
- **`A Linode named ... already exists`** - run `teardown.yml` or change
  `linode_label`.
- **A wait times out** - check LISH to see which stage is stuck, then
  `teardown.yml` and re-run. The stages themselves are safe to re-run
  (stage 1 re-rsyncs; stage 3 reuses the already-uploaded ISO), but the
  playbook is not resumable mid-flight.
- **ISO upload interrupted** - just re-run; the copy is checksummed and
  re-transferred on the next attempt.
- **WinRM never comes up but RDP does** - the LTSC unattend enables WinRM
  during specialize and first logon; if you customized the unattend, keep
  those `FirstLogonCommands`.

## Security notes

- The API token exists only on the control node and in Ansible memory - the
  guest (installer rootfs, temp volume, Windows disk) never sees it.
- WinRM is HTTP + basic auth + unencrypted on purpose (no certs on a fresh
  box) so Ansible can connect minutes after first boot. Acceptable for
  bootstrapping **behind a Cloud Firewall allowlist**; tighten or switch to
  HTTPS afterwards if the box will live longer.
- With `create_cloud_firewall: false`, RDP and WinRM are reachable from
  anywhere on the internet. Lock the ports to your IPs via
  `firewall_inbound_rules`.

## Licensing

Windows 10 Enterprise LTSC 2019 is in extended support until January 9, 2029;
LTSC 2021 mainstream support ends January 12, 2027. Volume-license media
installs unactivated until you apply a key (the playbook leaves the product
key empty); evaluation media is a 90-day trial. See the root README.

## Relation to the StackScript flow

The original StackScript flow (Cloud Manager / `linode-cli` with the UDF
variables) still works unchanged - both flows share this one script. Ansible
mode just adds the `ansible-stage1` / `ansible-stage3` entry points and moves
all API work to the playbook.

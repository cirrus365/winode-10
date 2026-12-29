# Ansible provisioning for winode (Windows 10 Enterprise LTSC)

One playbook that fully orchestrates a Windows 10 Enterprise LTSC install on
Linode. The repo's `install-windows.sh` runs in **ansible mode**: it only does
in-guest work (rsync the rootfs, VirtIO-repack the ISO, write install media),
while the playbook drives the whole Linode API - volume, boot configs, disks,
reboots and cleanup.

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

`inventory.ini` is gitignored (it's machine-local); recreate it after a fresh
clone if it is missing:

```ini
[all]
localhost ansible_connection=local
```

## Key variables

| Var | Notes |
|---|---|
| `linode_api_token` | Write access to Linodes + Volumes (+ Firewalls if used). Stays on the control node; the guest never sees it. |
| `windows_password` | Windows Administrator password (12+ chars, mixed classes). Also the WinRM password. |
| `local_iso_path` | Path to a **Windows 10 Enterprise LTSC 2021 x64 ISO on this machine**. Evaluation media comes from the Microsoft Evaluation Center; VLSC media works too. Uploaded to the Linode once per deploy - on a ~20 Mbps uplink expect ~30 minutes for the 4.6 GB transfer. |
| `windows_iso_url` | Optional fallback: if `local_iso_path` is empty the installer downloads the ISO from this URL instead. |
| `ssh_public_key_path` | Used for the installer phase's SSH auth. Auto-detects standard-named keys (`~/.ssh/id_ed25519.pub`, `~/.ssh/id_rsa.pub`); if your keys use custom names, set this explicitly (e.g. `~/.ssh/mykey.pub`). Without a key, password auth requires `sshpass` on the control node. |
| `linode_type` | `g6-standard-2` (4 GB) minimum sensible; Win10 wants 4 GB+ RAM. |

## What a run does, step by step

1. **Instance + volume** - creates an Ubuntu 22.04 Linode and a 30 GB block
   volume attached to it. No StackScript involved.
2. **Uploads** - `install-windows.sh` and your ISO land at `/root` over SSH.
3. **Stage 1** (`ansible-stage1`) - the script rsyncs the running rootfs onto
   the volume and drops a completion marker.
4. **Boot config surgery** - the playbook derives a `BLOCK` boot config from
   the image profile (grub2 kernel, sda=temp volume), reboots into it, and
   confirms the new boot via the marker file.
5. **Disk surgery** - deletes the image root/swap disks, creates a raw
   `Windows` disk at full plan size, re-attaches it as sdb in the BLOCK
   config, reboots, and confirms `/dev/sdb` exists.
6. **Stage 3** (`ansible-stage3`) - installs wimtools/distrobuilder/WoeUSB,
   VirtIO-repacks your ISO (no download needed), partitions the raw disk
   (8 GB NTFS media partition + empty target), copies the unattend.
7. **Windows boot config** - the playbook creates a `direct-disk` config and
   reboots into it. Unattended setup runs (RDP + WinRM + autologon are
   enabled by the LTSC unattend) - typically 10-25 more minutes.
8. **Verification** - waits for RDP (3389) then WinRM (5985), pings over
   WinRM, reports the edition, applies light post-config. Add your own tasks
   to the second play.
9. **Cleanup** - detaches/deletes the temp volume and removes the leftover
   Ubuntu/BLOCK boot configs, leaving a clean single-config Windows Linode.

## Re-runs and teardown

- Each run creates a **new** Linode; the playbook fails fast if
  `linode_label` already exists. Remove an old one with:

```bash
ansible-playbook teardown.yml
```

(teardown removes the Linode, the optional firewall, and any detached
`temp-<id>` volumes in the region.)

## Notes and caveats

- **Not yet exercised end-to-end against live Linode APIs** - the script
  logic is simulation-tested and the playbook is syntax-checked, but the
  first real run is the real test. Watch the Linode via LISH (GLISH) in
  Cloud Manager; the installer shows errors there.
- WinRM is HTTP + basic auth + unencrypted on purpose (no certs on a fresh
  box) so Ansible can connect minutes after first boot. Fine for
  bootstrapping behind a Cloud Firewall allowlist; tighten afterwards.
- The evaluation ISO is a 90-day trial. Licensed installs need your own
  key/media per Microsoft's terms (see the root README).
- Windows 10 Enterprise LTSC 2021 mainstream support ends January 12, 2027.
- The original StackScript flow (Cloud Manager / `linode-cli`) still works
  unchanged - it and this playbook share the same script; ansible mode just
  adds `ansible-stage1` / `ansible-stage3` entry points.

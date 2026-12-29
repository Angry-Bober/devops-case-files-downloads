# Supported environments — Volume 1 (DCF 0.4.1)

Last updated: 29 December 2026. This is a documentation update only. The installer, all fifteen lab IDs, ordering and verification rules remain unchanged. The docs-r2 ZIP is a new documentation wrapper, not a new qualified runtime.

| Environment | Status for this release |
| --- | --- |
| Windows host, VirtualBox 7.2.6, standard Ubuntu Server 26.04.1 LTS x86-64 guest | Qualified; recommended Windows route |
| KVM-accelerated QEMU, Ubuntu Server 26.04.1 LTS x86-64 guest | Qualified |
| Proxmox KVM, Ubuntu Server guest | Qualified guest route; Proxmox itself is optional, no claim for LXC |
| VMware Workstation, Linux-hosted VirtualBox, QEMU without KVM acceleration | Not qualified; outside release support scope |
| WSL2, physical Linux, shared/production systems, nested Linux containers | Not supported; do not install |

## What has been tested

The original v0.4.1 Reader Kit and installer were tested in dedicated Ubuntu guests.
Both KVM and Windows VirtualBox passed 99 integration tests (no skips),
all 15 cases in teaching order, initial failure and corrected state,
repeated verification, reset, cleanup, completion history, disconnected
operation, reboot and offline reinstall. The Windows VirtualBox test
used 2 vCPUs, 4 GiB assigned RAM, a 20 GiB disk, VirtualBox 7.2.6 and
Ubuntu Server 26.04.1 x86-64. The author executed the real VM test and
the recovered results were reviewed. This is not a certification of all
hypervisor versions or an independent security audit.

## Why a dedicated VM?

Some tasks change real files or user permissions inside the guest, while
others run services or real processes in isolated rootless Podman
containers. A full, disposable VM limits the impact of a mistake and
allows recovery using a clean snapshot. Keep personal and production data
outside the guest. Disable shared folders, shared clipboard, drag-and-drop
and device passthrough. Do not mount host runtime sockets. An environment
check is a prerequisite, not proof of complete isolation.

Do not bypass the installer guard for WSL or a physical Linux system.
Provider recognition in the engine does not establish support. No custom
OVA, subscription, separate physical server or Proxmox installation is
required for the Windows reader.

First installation needs internet access to obtain dependencies and the
pinned container image. After setup, disconnect all guest network adapters
and use the local console for offline practice.

Continue with [Windows VirtualBox setup](virtualbox-windows.md) or
[installation on a dedicated Ubuntu guest](install.md).

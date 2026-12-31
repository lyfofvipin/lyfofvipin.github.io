---
date: '2026-12-31'
tags:
- devops
- virtualization
- wsl
- linux
title: Virtualization Hands-On with VirtualBox and WSL

---

# Virtualization Hands-On with VirtualBox and WSL

Now that we know what a hypervisor, a virtual machine and an ISO file are, let's run Linux ourselves.

## 1. Types of Hypervisors

| Type | How it runs | Examples |
| --- | --- | --- |
| Type 1 (bare metal) | Directly on the hardware | Hyper-V, VMware ESXi |
| Type 2 (hosted) | As an application on a host OS | VirtualBox, VMware Workstation, Parallels Desktop |

Servers and cloud platforms generally use Type 1. For learning on a laptop, Type 2 is simple and convenient.

**KVM** is built into the Linux kernel and turns Linux itself into a hypervisor.

## 2. Before We Start

Virtualization must be enabled in the BIOS/UEFI settings. On Windows, we can check it in **Task Manager → Performance → CPU**.

## 3. Creating a VM in VirtualBox

1. Install VirtualBox and download the Fedora Workstation 45 ISO file.
2. Click **New** and give the VM a name.
3. Select the ISO file.
4. Set the memory, CPU and disk size, for example 4 GB, 2 CPUs and 25 GB.
5. Start the VM and follow the Fedora installer.

The memory and CPU given to a VM come from the host, so we should leave enough for the host.

## 4. Managing VirtualBox VMs from Commands

VirtualBox provides the `VBoxManage` command. On Windows, we may need to run it from the VirtualBox installation folder.

| Command | Purpose |
| --- | --- |
| `VBoxManage list vms` | List all VMs |
| `VBoxManage list runningvms` | List running VMs |
| `VBoxManage startvm "fedora"` | Start a VM |
| `VBoxManage startvm "fedora" --type headless` | Start without a window |
| `VBoxManage controlvm "fedora" acpipowerbutton` | Shut down normally |
| `VBoxManage controlvm "fedora" poweroff` | Force power off |

## 5. Snapshots

A **snapshot** saves the state of a VM, so we can return to it if something breaks.

```bash
VBoxManage snapshot "fedora" take "fresh-install"
VBoxManage snapshot "fedora" list
VBoxManage snapshot "fedora" restore "fresh-install"
```

Power off the VM before restoring. A snapshot is not a replacement for a backup.

## 6. The Quicker Way: WSL

**WSL** runs Linux inside Windows without the manual ISO installation. WSL 2 uses a lightweight VM built on Hyper-V technology.

Run this in PowerShell as Administrator:

```powershell
wsl --install
```

The version number is part of the Fedora name in WSL. Check the list first, and if a newer one such as `FedoraLinux-45` appears, use that name in the commands below.

| Command | Purpose |
| --- | --- |
| `wsl --list --online` | Show distros we can download |
| `wsl --install -d FedoraLinux-44` | Download and install a distro |
| `wsl -d FedoraLinux-44` | Start it |
| `wsl --list --verbose` | Show installed distros and their state |
| `wsl --terminate FedoraLinux-44` | Stop one distro |
| `wsl --shutdown` | Stop everything in WSL |
| `wsl --export FedoraLinux-44 backup.tar` | Take a backup |
| `wsl --import FedoraRestored C:\WSL\FedoraRestored backup.tar` | Restore a Backup
| `wsl -d FedoraRestored` | Starts A Backup
| `wsl --unregister FedoraLinux-44` | Permanently delete the distro and its data |

## 7. VirtualBox or WSL?

| VirtualBox | WSL |
| --- | --- |
| Full VM with its own virtual hardware | Linux integrated with Windows |
| Good for learning OS installation and networking | Good for commands and development |
| Uses more resources | Lightweight and quick to start |

## 8. Practical Assignment

1. Create a Fedora VM from an ISO file.
2. Take a snapshot, delete a test file and restore.
3. Start and stop the VM using commands.
4. Install a distro in WSL and compare the two.

# 02 · Virtualization

## million (workstation) — KVM + virt-manager
- Intel VT-x had to be enabled in the BIOS before KVM would run VMs.
- `virt-manager` manages the VMs; a **Kali Linux** VM is running for security practice.
- Planned: a Windows 11 VM.

```bash
sudo apt install -y qemu-kvm libvirt-daemon-system virt-manager
sudo usermod -aG libvirt,kvm $USER
egrep -c '(vmx|svm)' /proc/cpuinfo   # > 0 means hardware virtualization is on
```

## Proxmox VE node (laptop)
- Installed from a Ventoy USB (which also carries the Kali ISO).
- Lesson learned: the node showed `NO-CARRIER` on its NIC because the cable run to the
  modem was too long / missing. Fix in progress: a switch close to the modem.

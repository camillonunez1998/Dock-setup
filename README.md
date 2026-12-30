# PORT Connect USB-C 2x4K Dock (DisplayLink) on RHEL 10.2

How to get the dock working on an HP laptop running RHEL 10.2 with Secure Boot enabled.

## Environment

| Item | Value |
|---|---|
| Dock | PORT Connect USB-C Universal Dual 4K Dock |
| Video chip | DisplayLink, USB ID `17e9:6000` |
| OS | RHEL 10.2 |
| Working kernel | `6.12.0-211.67.1.el10_2.x86_64` |
| Secure Boot | Enabled |
| Laptop | HP, a single USB-C port (on the dock, the one marked with the lightning bolt) |

## Summary

- USB, Ethernet and charging work without any driver.
- Video for the two monitors uses DisplayLink, which on Linux needs the **EVDI (Extensible Virtual Display Interface)** kernel module plus Synaptics' userspace service.
- With Secure Boot, the EVDI module built by **DKMS (Dynamic Kernel Module support)** must be signed with an enrolled **MOK (Machine Owner Key)** key.

## 1. Physical connection

Connect the dock to the laptop through the USB-C port marked with the lightning bolt **on the dock**. If the other port is used, `lsusb` shows nothing new.

Check:

```bash
lsusb | grep -i -E "17e9|displaylink"
```

## 2. Repositories and dependencies

```bash
sudo subscription-manager repos --enable codeready-builder-for-rhel-10-$(arch)-rpms
sudo dnf install https://dl.fedoraproject.org/pub/epel/epel-release-latest-10.noarch.rpm
sudo dnf install dkms kernel-devel-$(uname -r) kernel-headers gcc make libdrm-devel
```

## 3. Install the driver

Uses the community project [displaylink-rpm](https://github.com/displaylink-rpm/displaylink-rpm/releases).

- Download the **CentOS Stream 10** RPM (RHEL 10 shares its base).
- It must be the `.x86_64.rpm`. A `.src.rpm` cannot be installed with `dnf`.
- Version used: `displaylink-1.15.1-2.github_evdi` (EVDI 1.15.x, which fixes the build on EL 10.2).

```bash
sudo dnf install ~/Downloads/centos*.x86_64.rpm
```

Check that DKMS built EVDI for the running kernel:

```bash
sudo dkms status
# evdi/1.15.1-2.github_evdi, 6.12.0-211.67.1.el10_2.x86_64, x86_64: installed
```

## 4. Secure Boot: enroll the DKMS key

DKMS generates its own signing key at `/var/lib/dkms/mok.pub`.

```bash
sudo mokutil --import /var/lib/dkms/mok.pub
```

1. Set a temporary password.
2. Reboot (`systemctl reboot -i` if GNOME blocks the reboot).
3. On the blue MOK screen: **Enroll MOK → Continue → Yes →** password **→ Reboot**. You may have to press multiple key during the boot to access the MOK screen.

Check that the key was enrolled:

```bash
mokutil --list-enrolled | grep -i dkms
```

## 5. DisplayLink service

The service is called `displaylink-driver` (not `displaylink`) and is `static`: it is not enabled with `enable`, a udev rule starts it when the dock is plugged in.

```bash
lsmod | grep evdi
systemctl status displaylink-driver | head -5   # should be active (running)
```

If it does not start, unplug and replug the dock.

## 6. Problem with the newer kernel (no network)

After the reboot in step 4, the system booted a newer kernel (ending in `.70`) with **no network at all** (no Wi-Fi, no Ethernet, no network drivers in `lsmod`). EVDI had only been built for kernel `.67.1`.

Fix applied: boot the `6.12.0-211.67.1.el10_2` kernel from the GRUB menu.

To make it the default:

```bash
sudo grubby --set-default-index=1   # adjust to match the kernel list
```

Pending: find out why kernel `.70` boots without network drivers (likely an incomplete install) and whether DKMS built EVDI for it (`sudo dkms status`).


## Notes

- EVDI has to be built for each kernel. DKMS does this when a new kernel is installed, but it can fail if EVDI lags behind the kernel.
- With Secure Boot, the built module must be signed with the enrolled key, or the kernel rejects it.
- Sources: [displaylink-rpm](https://github.com/displaylink-rpm/displaylink-rpm), [EVDI](https://github.com/DisplayLink/evdi/releases).

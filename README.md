# OrangePi4ProKernel
OrangePi4Pro Kernel 6.6.98-sun60iw2 with TUN and WireGuard drivers
```markdown
# Orange Pi 4 Pro (Allwinner A733 / `sun60iw2`) — Custom Kernel `.deb` Build Guide (WireGuard & TUN/TAP)

This guide documents how to compile custom Linux `6.6.98` kernel `.deb` packages for the **Orange Pi 4 Pro** 
using `orangepi-build`, with **WireGuard** and **Universal TUN/TAP** enabled as loadable modules, 
and how to install them safely on a system running a split-boot setup (microSD + NVMe SSD).

## Prerequisites

- An x86_64 or arm64 Linux build host with sufficient disk space and RAM.
- [`orangepi-build`](https://github.com/orangepi-xunlong/orangepi-build) cloned locally (e.g., `~/orangepi-build`).
- Target device: **Orange Pi 4 Pro** running Debian (`bookworm`).

## 1. Build the Kernel `.deb` Packages

Run `build.sh` inside your `orangepi-build` directory with interactive kernel configuration enabled:

```bash
cd ~/orangepi-build
sudo ./build.sh BOARD=orangepi4pro BRANCH=current BUILD_OPT=kernel KERNEL_CONFIGURE=yes

```

When `menuconfig` opens, ensure the following options are enabled (as modules `M` or built-in `*`):

* **WireGuard:**
`Device Drivers` → `Network device support` → `WireGuard secure network tunnel` (`CONFIG_WIREGUARD=m`)
* **Universal TUN/TAP:**
`Device Drivers` → `Network device support` → `Universal TUN/TAP device driver support` (`CONFIG_TUN=m`)

Save the configuration and exit. The build process takes ~45–50 minutes depending on your host hardware.

### Output Artifacts

Once finished, the compiled `.deb` packages are located in `~/orangepi-build/output/debs/`:

| Package | Description | Install on Target? |
| --- | --- | --- |
| `linux-image-current-sun60iw2_1.1.0_arm64.deb` | Kernel image and modules | **Yes** |
| `linux-dtb-current-sun60iw2_1.1.0_arm64.deb` | Device Tree Blobs (DTB) | **Yes** |
| `linux-headers-current-sun60iw2_1.1.0_arm64.deb` | Kernel headers (for DKMS, optional) | **Yes** |
| `linux-image-current-sun60iw2-dbg_1.1.0_arm64.deb` | Debug symbols (~115 MB) | **No** |

Copy the packages (excluding `-dbg`) to a USB flash drive or transfer them to the Orange Pi 4 Pro via `scp`.

---

## 2. Check Boot Layout & Back Up `/boot` (Important for NVMe / microSD Setups)

On the Orange Pi 4 Pro, check where `/` and `/boot` are mounted before installing:

```bash
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINT
uname -a

```

If you are running your root filesystem (`/`) on NVMe (`/dev/nvme0n1p1`) while booting with a microSD card still inserted (e.g., mounted at `/media/orangepi/opi_root`), check both `orangepiEnv.txt` files to confirm the UUID:

```bash
cat /boot/orangepiEnv.txt
cat /media/orangepi/opi_root/boot/orangepiEnv.txt

```

Back up the current `/boot` directory before making changes:

```bash
sudo cp -a /boot /boot.bak_$(date +%Y%m%d)

```

---

## 3. Install the `.deb` Packages

Navigate to the directory containing the copied packages (e.g., `~/Downloads/` or your USB drive) and install them with `dpkg`:

```bash
sudo dpkg -i linux-image-current-sun60iw2_1.1.0_arm64.deb
sudo dpkg -i linux-dtb-current-sun60iw2_1.1.0_arm64.deb
sudo dpkg -i linux-headers-current-sun60iw2_1.1.0_arm64.deb

```

Verify that `update-initramfs` completes without errors:

```text
update-initramfs: Generating /boot/initrd.img-6.6.98-sun60iw2
update-initramfs: Converting to u-boot format

```

Reboot the board:

```bash
sudo reboot

```

---

## 4. Verify the Modules & Kernel Version

After rebooting, reconnect via SSH and verify the kernel and newly built modules:

```bash
uname -a
sudo modprobe wireguard && sudo modprobe tun
lsmod | grep -E "wireguard|tun"

```

Expected output:

```text
tun                    53248  0
wireguard              73728  0
libchacha20poly1305    12288  1 wireguard
libcurve25519_generic  36864  1 wireguard

```

> **Note on split-boot (microSD + NVMe):**
> If `uname -a` still shows the older build tag (e.g., `#1.0.8`) after rebooting, U-Boot is still reading `/boot` from the microSD card rather than NVMe. Because the kernel version string (`6.6.98-sun60iw2`) matches, the new modules from `/lib/modules/6.6.98-sun60iw2` on NVMe will still load fine.
> If you want the board to boot the newly compiled `#1.1.0` kernel image itself, back up and sync `/boot` to the microSD card:
> ```bash
> sudo cp -a /media/orangepi/opi_root/boot /media/orangepi/opi_root/boot.bak_1.0.8
> sudo cp -af /boot/* /media/orangepi/opi_root/boot/
> sudo reboot
> 
> ```
> 
> 

---

## 5. Install WireGuard Userspace Tools

Having the kernel module is only half the setup—install `wireguard-tools` to get the `wg` and `wg-quick` commands:

```bash
sudo apt update
sudo apt install -y wireguard-tools

```

Now you can generate keys, create `/etc/wireguard/wg5.conf`, and bring up the interface:

```bash
sudo wg-quick up wg5
sudo wg show

```

```

```

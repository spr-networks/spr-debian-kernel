# spr-debian-kernel

Raspberry Pi kernel builder for Raspbian Trixie (rpi-6.18.y, 6.18.67).

Cross-compiles the full kernel with the following enabled on top of `bcm2712_defconfig`:
- ath12k (Qualcomm WiFi 7 / WiFi 6E)
- r8169 (RTL8125B 2.5GbE)
- MACsec (`CONFIG_MACSEC=m`)
- KVM + VFIO (PCIe passthrough)
- Virtio (net, blk, scsi, fs, vsock, 9p)

Includes mac80211/cfg80211 debugfs and the mt7996 fixed-rate TX status fix.

Prototype, off by default: `dtoverlay=pcie1-dma-pool-pi5` (in place of
`pcie-32bit-dma`) confines DMA from the external PCIe x1 port to a reserved
128MB region (a 64MB restricted DMA pool and a 64MB dma-buf heap,
`/dev/dma_heap/pcie1-user-dma`, for a userspace driver), enforced by the root
complex's inbound window. `dtoverlay=rp1-dma-pool-pi5` does the same for
RP1 with a 64MB pool at 0x50000000 (Ethernet, USB and the DMA engine).
`uio_pci_generic` signals the device's MSI instead of INTx when it has one
(`CONFIG_SPR_UIO_PCI_GENERIC_MSI`), for the userspace driver's interrupts.
Tested on a CM5 (D0) with MT7990 WiFi. The BCM2712 IOMMU patches and their
write-up are on the `pi-iommu-pcie-isolation` branch; they do not isolate that
port on a CM5 (D0) and are not part of this build.

## Build locally

```bash
./build.sh
DEFCONFIG=bcm2711_defconfig SRC_VOLUME=kernel-src-pi4 \
  OUTPUT_DIR="$PWD/output/pi4" ./build.sh  # Pi 4, 4 KB pages
```

Source is cloned into a Docker volume, not the working tree — 12 netfilter
sources differ only in case (`xt_DSCP.c` vs `xt_dscp.c`) and a case-insensitive
host filesystem like macOS APFS clobbers them. Builds for the host arch by
default; override with `PLATFORM=linux/amd64 ./build.sh`. The source is pinned
to Raspberry Pi commit `6cdfebf898a15e104d702ee769bb1bdde402a6a4` so a
release tag always builds the same kernel version.

## CI build

Push a tag to trigger the GitHub Actions workflow:

```bash
git tag v6.18.67
git push origin v6.18.67
```

```
https://github.com/<org>/spr-debian-kernel/releases/download/latest/
```

The default 16 KB packages remain on the versioned and `latest` releases.
The 4 KB Pi 4 packages are published separately as a `pi4-<version-tag>`
prerelease and stored in `output/pi4/` for local builds.

## Output

- `linux-image-*.deb` — kernel + all modules
- `linux-headers-*.deb` — headers for out-of-tree module builds
- `linux-libc-dev-*.deb` — kernel headers for userspace

## Install on Pi 5

Starting with `v6.18.60-6`, builds use the `-spr-rpi-2712` suffix for Pi 5 / CM5 and
`-spr-rpi-v8` for Pi 4. The `-rpi-2712` and `-rpi-v8` suffixes let
Raspberry Pi OS's existing `raspi-firmware` hooks copy the kernel, initramfs,
device trees, and overlays to `/boot/firmware`; no SPR boot hooks are added.
This requires `raspi-firmware` and `initramfs-tools`, a mounted firmware
partition, and boot configuration selecting those files (normally
`kernel_2712.img` with `auto_initramfs=1` on Pi 5).

Install the matching image and headers, then verify the boot copies before
rebooting:

```bash
sudo dpkg -i linux-image-*.deb linux-headers-*.deb
cmp /boot/vmlinuz-6.18.67-spr-rpi-2712 /boot/firmware/kernel_2712.img
cmp /boot/initrd.img-6.18.67-spr-rpi-2712 /boot/firmware/initramfs_2712
sudo reboot
```

The new release name also changes the module directory; rebuild any DKMS
modules against the matching headers. Previously published `-v8-16k+` and
`-v8+` packages, including `v6.18.60-5`, still need manual boot-file setup.

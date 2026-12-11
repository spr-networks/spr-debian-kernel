# PCIe1 IOMMU isolation on the Pi 5 (prototype)

Puts every device on the Pi 5's external PCIe x1 port (`pciex1`, for example
MediaTek WiFi and a PCIe NIC behind a switch) behind the SoC IOMMU. Endpoint
DMA can then reach only memory mapped for DMA in that IOMMU's domain, instead
of all of RAM. Patches `0005`–`0010` add this. It is off unless the overlay is
loaded.

**Status: the IOMMU overlay (`pcie1-iommu-pi5`) does not confine DMA on the one board tested; do not use it. Use `pcie1-dma-pool-pi5` instead (see below).** On a
CM5 (BCM2712 D0), DMA from the external PCIe port never reaches IOMMU2. Devices
then use their IOVAs as physical addresses, so the overlay breaks drivers and
can corrupt memory. See [Hardware test](#hardware-test-cm5-d0-2026-12-02).
The patches build (`W=1`, `checkpatch --strict`, full `build.sh`), and the
software side works: groups, attach, VFIO type1v2, isolated MSI.

## Hardware facts this relies on

| Fact | Source |
|---|---|
| On BCM2712 **D0**, inbound PCIe1 traffic goes through IOMMU2, shared with the HEVC decoder and PISP-BE | Raspberry Pi engineer, [forum t=391572](https://forums.raspberrypi.com/viewtopic.php?t=391572) |
| On **C1**, a different instance (IOMMU8) is listed for PCIe0/1 but is not in DT and is unverified | same thread |
| The IOMMUs have no requester IDs, groups or regions: one translation context per instance | same thread; [raspberrypi/linux#6834](https://github.com/raspberrypi/linux/issues/6834) |
| Once initialised, an IOMMU passes addresses below its aperture (default 40 GB) through untranslated | driver source; same forum thread |
| Nothing outside the Arm cores snoops the CPU caches; PCIe DMA is not coherent | same forum thread; no `dma-coherent` in DT |

Two consequences follow:

- **The most precise isolation possible is one IOMMU group for the whole port.**
  WiFi and Ethernet on the same port can reach each other's mapped buffers, but
  not the rest of RAM.
- **The stock driver would not confine anything, even if attached.** The
  pass-through window covers all RAM. PCIe1's inbound window (bus 64 GB → AXI 0)
  also doesn't line up with IOVAs in the aperture.

Earlier community attempts failed for these reasons. Their vfio-pci `-22` comes
from VFIO's `IOMMU_CAP_CACHE_COHERENCY` check (`vfio_main.c`), which this driver
always failed.

## What the patches do

| Patch | Change |
|---|---|
| `0005` | **Per-domain page tables.** Previously every domain shared one set of tables and `attach_dev` never touched the hardware, so DMA-API mappings stayed live after VFIO took over, and the reverse. Attach now points the IOMMU at the domain's tables and flushes the TLB and IOMMU cache. Adds a blocked domain, and a safety net so the hardware never walks freed tables. Also fixes `GFP_KERNEL` under a spinlock, `iova_to_phys` returning garbage for unmapped IOVAs (VFIO unpins by it), and an infinite loop in `unmap`. |
| `0006` | **PCIe masters via `iommu-map`**, accepted only on D0 and only when the IOMMU has no pass-through. Anything else falls back to dma-direct rather than handing out IOVAs the hardware never translates. Adds opt-in `bcm2712_iommu.allow_noncoherent_vfio=1`, which claims cache coherency so VFIO will accept the device. |
| `0007` | **Fault reporting.** Polls the sticky fault flags (no IRQ is described in DT) and logs `DMA fault: unmapped/read-only/beyond-aperture`. Adds `/sys/kernel/debug/bcm2712-iommu/<iommu>/status` with aperture, live domain, mapped pages, TLB counters and fault history. |
| `0008` | **System sleep and unbind.** Suspend used to disable the IOMMU (making it transparent) in the late phase, while endpoints and VFIO devices can still DMA until noirq. With the aperture at 0, that DMA would hit real RAM. Now it blocks (blank table, still enabled) in noirq, ordered after all consumers via fw_devlink, and restores before they get bus mastering back. Also forbids sysfs unbind, which left dangling state, and drops an unlocked `dev_iommu_priv_set()`. |
| `0009` | **`brcm,isolated-msi`** on the brcmstb RC: marks its internal MSI domain `IRQ_DOMAIN_FLAG_ISOLATED_MSI`, so `vfio_iommu_type1` accepts the group without `allow_unsafe_interrupts`. |
| `0010` | **Overlay `pcie1-iommu-pi5`**: IOMMU2 aperture at IOVA 0 (no pass-through), keeping its 4 GB size for HEVC and PISP-BE. `pciex1` gets an inbound window bus 0–2 GB → AXI 0–2 GB (which caps its devices' IOVAs below 2 GB), `iommu-map` → IOMMU2, and the RC's internal MSI decoder. The `vfio` parameter also disables HEVC and PISP-BE, sets `brcm,isolated-msi`, and shrinks the aperture to the 2 GB window. |

### Interrupts

The overlay switches `pciex1` from the MIP1 MSI controller to the RC's own MSI
decoder, as `pcie-32bit-dma-pi5` does. MSI writes are intercepted inside the
RC, so they never reach the IOMMU and need no IOVA mapping. No inbound window
reaches any other MSI controller, so an endpoint can only raise this RC's 32
vectors.

That is per-RC isolation, not the per-device check the kernel's definition of
isolated MSI asks for. Because the whole port is a single IOMMU group, it still
keeps a VFIO user inside its own group, with one exception: endpoints can also
forge the root port's own interrupts (AER/PME). That is why the flag is opt-in
(`vfio` overlay parameter).

## Enabling

`/boot/firmware/config.txt` (Pi 5 D0 or Pi 500; don't combine with `pcie-32bit-dma-pi5`):

```
dtoverlay=pcie1-iommu-pi5
```

That is enough for host drivers (mt76, r8169, NVMe and so on). They use the DMA
API as before, now through IOMMU2 in strict mode, so unmaps are flushed before
returning.

For VFIO, use the `vfio` parameter and add the coherency opt-in to `cmdline.txt`:

```
dtoverlay=pcie1-iommu-pi5,vfio
```
```
bcm2712_iommu.allow_noncoherent_vfio=1
```

Then bind every endpoint in the group to `vfio-pci`. Bridges (the root port,
switch ports) can stay on `pcieport`:

```bash
for d in /sys/bus/pci/devices/0001:*; do
  case $(cat "$d/class") in 0x0604*) continue ;; esac
  echo vfio-pci > "$d/driver_override"
  [ -e "$d/driver" ] && echo "${d##*/}" > "$d/driver/unbind"
  echo "${d##*/}" > /sys/bus/pci/drivers_probe
done
```

Other parameters: `bcm2712_iommu.fault_poll_ms=` (default 1000, 0 off) and
`bcm2712_iommu.pcie_any_stepping=1`. The latter is for experiments on C1 or
CM5, where it is unknown which IOMMU sees the port's traffic.

## Verifying

On the Pi, as root:

```bash
tests/pcie1-iommu-check.sh                        # D0, overlay, no pass-through, one group
tests/pcie1-iommu-check.sh iperf3 -c HOST -t 10   # IOMMU2 TLB counters must rise
tests/vfio-smoke.py 0001:01:00.0                  # vfio mode: viable group, type1 attach, map/unmap
```

What to check, in order:

1. `dmesg | grep iommu` shows IOMMU2 with `aperture 0x0..0x100000000 ... no pass-through`
   (`0x0..0x80000000` in VFIO mode).
   The port's devices print `of_xlate: MMU 1000005100.iommu`, with no
   `not a BCM2712D0` refusals.
2. All `0001:*` devices are in one group, with type `DMA`. In base mode the
   HEVC decoder (`1000800000.codec`) and PISP-BE (`1000880000.pisp_be`) are in
   it too.
3. **The traffic is really translated.** With HEVC and camera idle, the `tlb:`
   counters in the status file rise under WiFi/Ethernet load and stay flat when
   idle. This is the check that the D0 topology claim holds for your board.
4. No `DMA fault` lines during normal use. A fault means a device touched an
   IOVA it had no mapping for: a driver bug, or exactly the kind of access this
   is meant to stop.
5. In VFIO mode, `vfio-smoke.py` completes, and while it is paused
   (`VFIO_SMOKE_PAUSE=1`) the status file shows an `unmanaged` domain.

A positive confinement test (a device faulting on an unmapped IOVA) needs a
device-specific way to trigger DMA, for example a VFIO user program pointing a
descriptor ring outside its mapping. It isn't scripted here.

## Hardware test: CM5 (D0), 2026-12-02

Board: Raspberry Pi Compute Module 5 Rev 1.0, BCM2712 D0. The firmware applies
`bcm2712d0` and the D0 pinctrl compatibles are present. The port has an ASM1182e
switch with an RTL8125B and an MT7990 behind it.

| Check | Result |
|---|---|
| Overlay applied, IOMMU2 `no pass-through`, all `0001:*` in one group | yes |
| `mt7996e` probe through IOMMU2 | MCU timeout (works on the stock config) |
| IOMMU2 TLB counters / faults during endpoint DMA | 0 / 0 |
| VFIO: viable group, type1v2 attach, isolated MSI, `vfio-smoke.py` | pass |
| `pcie-dma-path-probe` (1:1 window), tally DMA to bus = phys(own page) | written to that physical page, no fault |
| `vfio-dma-path-probe`, buffer mapped at IOVA = phys(decoy page) | written to the decoy page, VFIO mapping ignored |
| `pcie-dma-path-probe` with the stock window (`BUS_OFFSET=64GB`) | written to the physical page, no fault |
| IOMMU block scan (read-only module) | IOMMUs at `0x5000`-`0x5300` only. `0x5380` reads `MMUB` (cache), `0x5400` reads `ASG ` (no IOMMU8) |
| IOMMU2 register block vs IOMMU4/5 | same layout, no extra PCIe controls |
| `tests/iommu-canary` on each IOMMU (identity map + hole page, in-RAM target) | IOMMU1 (eMMC, 131k TLB hits seen), 3, 4, 5 (RP1, hits seen), 6: **none** in the PCIe1 path; IOMMU0 (VPU firmware) untested |
| `0x5380`/`0x5400` | aliases of the IOMMU cache (`0x5b00`) and an `ASG` block (`0x5b80`), no routing controls |
| 256 MB 1:1 inbound window (`tests/pcie1-window-test-overlay.dts`) | write inside lands; writes to 3 regions outside are **dropped by the RC** |
| RC inbound registers (read-only dump, stock `pcie-32bit-dma` config) | PCIe1: only BAR1 enabled (bus 0-2 GB -> RAM 0). PCIe2/RP1: DRAM, its own 4 MB window, the MIP0 page |
| Outside-window write, root port error status | dropped and nothing latched (2712 suppresses UR/decode-error replies) |
| Window address aliasing (bus offset bit 32, 36, 40, 63 added to an in-window page) | none: the full address is compared |
| ACS on the root port / ASM1182e ports | none: MT7990 <-> RTL8125 peer-to-peer can't be blocked |

Conclusion: on this board, PCIe1 inbound DMA goes through none of IOMMUs
1-6, whatever the inbound window. What does confine it is the RC's inbound
window: the RC drops DMA outside `dma-ranges` (error replies are suppressed on
2712, so it's silent). The claim that D0 routes PCIe1 through IOMMU2 does not hold
here. The address layout matches a D0 with no IOMMU8. The disabled IOMMUs
(`0x5000`, `0x5080`, `0x5180`, `0x5300`) are untested. Enabling them risks
other masters, such as eMMC.

Driver lesson: `hw_init` only `WARN`s on a bad `DEBUG_INFO` and carries on
programming the block. A test node at `0x5400` made it write IOMMU settings
into an unknown peripheral. It should refuse to probe instead.

## What works instead: `pcie1-dma-pool-pi5` (restricted DMA pool)

A DMA firewall, not an IOMMU: one fixed region for the whole port, with no
translation and no isolation between the cards behind it.

- Patch 0011 adds the overlay. It reserves 256 MB at `0x40000000` as a
  `restricted-dma-pool`, points `pciex1` at it with `memory-region`, and makes
  the pool the RC's only inbound window, 1:1, with the RC-internal MSI target.
- `CONFIG_DMA_RESTRICTED_POOL=y` (in `spr.config`): drivers allocate coherent
  buffers from the pool and bounce streaming DMA through it, unchanged.
- Enable it by replacing `dtoverlay=pcie-32bit-dma` with
  `dtoverlay=pcie1-dma-pool-pi5` in `config.txt`.

Tested on the CM5 D0 (6.18.66 + patches, tryboot):

| Check | Result |
|---|---|
| Boot log | pool created at `0x40000000`; assigned to the RC, root port, switch ports, `r8169` and `mt7996e`; `IB MEM 0x0040000000..0x004fffffff` only |
| `mt7996e` (MT7990) | firmware loads, MSIs arrive, scans find 10-11 BSSes on 2.4 and 5 GHz |
| `r8169` (RTL8125) | probes, PHY attaches; traffic untested (no cable on `eth1`) |
| Pool use | ~19 MB of 256 MB with both drivers up; default swiotlb unused; no swiotlb or DMA errors |
| RTL8125 counter dump to RAM outside the pool (3 regions) | dropped |

A userland driver (such as `barely-ap`) must put its DMA buffers inside the
region; the RC drops anything outside it. The region is reserved, so
ordinary user pages (malloc, hugepages) are never inside it, and
`STRICT_DEVMEM` blocks mapping it through `/dev/mem`. The driver needs a
small kernel helper that allocates from the pool (`dma_alloc_coherent` on a
device behind the port) and lets it `mmap` the buffers.

Interrupts for a userspace driver (`tests/userspace-irq-probe.c`, RTL8125,
pool overlay active, NIC timer and PHY-loopback link change as sources):

| Path | Result |
|---|---|
| VFIO no-IOMMU (`CONFIG_VFIO_NOIOMMU`, `vfio.enable_unsafe_noiommu_mode=1`), MSI-X / MSI / INTx | all delivered to the eventfd |
| `uio_pci_generic` (`CONFIG_UIO_PCI_GENERIC`), INTx | delivered; INTx is a shared GIC level line |

VFIO no-IOMMU taints the kernel and has no DMA mapping calls: the driver
supplies bus addresses itself, which must lie in the pool.

## Limits and open questions

- **One group per port.** Devices on the port can reach each other's mapped
  buffers. In base mode HEVC and PISP-BE share the domain too, so an endpoint
  can reach their live video and camera buffers.
- **VFIO is not coherent.** `allow_noncoherent_vfio` keeps isolation intact,
  but the VFIO user owns cache maintenance. QEMU guests with DT/ACPI that
  describe PCIe as coherent will see stale data. Test VMs with care.
- **2 GB of IOVA for the port.** That is plenty for host drivers. VFIO
  guests can only map memory that fits in `0–2 GB` IOVA.
- **TLB pressure.** Raspberry Pi has warned that endpoint DMA through these
  IOMMUs can starve real-time masters (display) via the shared IOMMU cache.
  This doesn't matter on a headless router.
- **Assumed hardware behaviour, to confirm on a board:**
  - Swapping `PT_PA_BASE` while the IOMMU stays enabled is safe. Disabling it
    instead would make it transparent.
  - The fault flags are write-one-to-clear.
  - `VIO_ADDR` is logged raw because its encoding is undocumented.
- **Not covered:** RP1's onboard Ethernet. It sits behind IOMMU5 with the other
  RP1 masters (USB, DMA, …). Removing that IOMMU's pass-through would need every
  RP1 driver to be IOMMU-aware. RP1 also runs no third-party firmware.

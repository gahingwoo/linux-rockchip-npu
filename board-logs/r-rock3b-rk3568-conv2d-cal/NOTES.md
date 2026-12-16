# ROCK 3B (Radxa, RK3568, 8 GiB): conv2d-cal + MobileNetV1 int8 on the NPU via mainline rocket + Mesa Teflon (RFC v6 series)

Kernel: v7.4-rc4 + 13-patch RK3568 rocket series "RFC v6",
Message-Id 20261216081143.2332759-1-midgy971@gmail.com (branch v6final,
local test build; booted as extlinux l18, rocket.ko modprobed).
Userspace: Mesa fork midgy971/mesa branch rk3568-teflon-v5-gahing @ faa7abf6a9f7,
libteflon.so (Mesa MR !47499).

Results (2026-12-16):
- conv2d-cal.tflite (1,80,80,16)->(1,40,40,128) uint8: NPU vs CPU maxdiff=1, 256 distinct
  values, computes (run.log).
- MobileNetV1 int8 (mobilenet_v1_1.0_224_quant.tflite) + cat.bmp: NPU top1 = CPU top1
  (class 550), maxdiff=1, exact=99.2%; 129.5 ms NPU vs 155.9 ms CPU (run.log).
  The timing is a single run of delegate load + interpreter init + one invoke
  (not an average over N runs). An LD_PRELOAD ioctl counter shows 2
  DRM_IOCTL_ROCKET_SUBMIT calls per NPU inference, i.e. Teflon delegates the
  graph in two submits rather than falling back to the CPU per op. The remaining
  gap vs the ~6 ms seen on RK3566 boards is mostly the clock: this DT assigns
  clk_npu to 200 MHz (PVTPLL; mainline has no RK3568 NPU devfreq yet), confirmed
  at 200 MHz in clk_summary, while the vendor DVFS runs the NPU much higher.
- 20x open/close of /dev/accel/accel0 after submits: 0 WARNING/BUG in dmesg
  (no rk_iommu_domain_free WARN_ON from rocket_postclose).
- No BUS_ERROR, no job timeouts.

The >4 GiB fixes this 8 GiB board needed (v6 patches 11 and 13): the RK3568 NPU MMU
page walker is 32-bit for table fetches (page tables kept below 4 GiB via GFP_DMA32,
40-bit PA kept in PTEs) and the NPU AXI master is 32-bit (GEM BO pages kept below 4 GiB), otherwise BUS_ERROR at IOVA 0 / DMA_READ_ERROR.

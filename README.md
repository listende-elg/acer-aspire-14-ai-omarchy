# Acer Aspire 14 AI (A14-11M / `Tiguan_SX1`) Omarchy Hardware Bring-Up

- **Model:** Acer Aspire 14 AI (`A14-11M`), motherboard `Tiguan_SX1`, SMBIOS `SX1-Aspire 16 AI-Tiguan_SX1`, BIOS `V1.09`
- **SoC:** Qualcomm Snapdragon X `X126100` (`qcom,x1p42100`), 32 GB RAM, 1 TB NVMe
- **Kernel verified on:** `7.3.8-26-omarchy` (`linux-omarchy-dtbs 7.3-189`)
- **Are we ARM yet upload:** `FW-9NJCTYKK4T` (26 new firmware files)

## Bare-Metal Verified Fixes

| Feature | Status | Verification Evidence |
|---|---|---|
| Speakers (2x WSA8845) + Lid DMICs + 3.5mm Headset + HDMI/DP Audio | Working | 440 Hz speaker-to-DMIC loopback Goertzel FFT: ambient `1.0/1.3` -> playback `46.7/43.4` (+33 dB L/R) |
| Qualcomm Iris HW Video Encode/Decode | Working | `/dev/video0` & `/dev/video1`: 720p H.264 encode 5.56x (167 FPS), 1080p decode 8.46x (254 FPS) |
| Open-Lid Deep Sleep (`deep` / AOSD + CXSD) | Working | 32s open-lid `systemctl suspend`: `aosd`/`cxsd`/`apss`/`ddr` all `Count: 1`, `28.72s` @ 19.2 MHz, zero spurious wakeups |
| IR Camera (Himax HM1092) | Working | In-tree `hm1092.ko` on `cci0_i2c0 @ 0x24` / `csiphy0` (`gpio83`+`gpio40`+`gpio109`), 648x368 Y10P live frames + color bars verified |
| 5MP RGB Webcam (OmniVision OV05C10) | Working | Patched `ov05c10.ko` (OF match + `set_ctrl` runtime-PM fix) on `cci1_i2c1 @ 0x10` / `csiphy4` (`gpio83`+`gpio37`+`gpio237`), live 2800x1576 Bayer & PipeWire/libcamera SoftISP AE/AWB color photos verified |

## Files in This Bundle

1. `01-x1p42100-acer-aspire-14-ai.dts.patch` — DTS additions for Audio, Iris, Lid wakeup, and Dual Cameras (`hm1092` + `ov05c10`).
2. `02-acer-aspire-14-ai-audio/PKGBUILD` — AudioReach topology package for `X1P42100-ACER-Aspire-14-AI-tplg.bin.xz`.
3. `03-alsa-ucm-conf-acer-aspire-14-ai.patch` — UCM2 regex fix (`SX1-Aspire 1[46] AI-(Venue|Tiguan)_SX1`).
4. `04-acer-aspire-14-ai-firmware-iris.md` — `qcvss8380_pa.mbn.xz` firmware addition metadata.
5. `05-ov05c10-driver/` — Patched `ov05c10.c`, unified diff against `intel/ipu6-drivers`, `Makefile`, and `dkms.conf`.
6. `06-wireplumber-hide-raw-x1p42100-camss.conf` — Hides raw `platform-acb7000.isp` V4L2 nodes so camera pickers only show libcamera sources.

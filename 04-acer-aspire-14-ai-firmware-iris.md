# `acer-aspire-14-ai-firmware` — Add Qualcomm Iris Video Firmware (`qcvss8380_pa.mbn`)

- **Windows DriverStore path:** `qcdx8380.inf_arm64_5b5305d86899b06a/qcvss8380_pa.mbn`
- **Target path:** `/usr/lib/firmware/qcom/x1p42100/ACER/A14-11M/qcvss8380_pa.mbn.xz`
- **Uncompressed SHA-256:** `576813deb54208e658b7159dd818fc52802b63fd887e1e8ae581c3ac613b4ffb`
- **Are we ARM yet firmware upload reference:** `FW-9NJCTYKK4T`
- **Verification:** `qcom-iris` registers `/dev/video0` (decoder) and `/dev/video1` (encoder); `ffmpeg` verified 720p H.264 HW encode (`h264_v4l2m2m -pix_fmt nv12`) at 5.56x (167 FPS) and 1080p H.264 HW decode at 8.46x (254 FPS).

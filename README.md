# vendor/samsung/q2q

Proprietary vendor blobs for the Samsung Galaxy Z Fold3 5G (`SM-F926B`, `q2q`) on LineageOS 24.0 (Android 17).

## Sources

- **Samsung/Qualcomm stock firmware:** `F926BXXSJJZH3` (Android 15) for `SM-F926B` (`q2q`)
- **Kernel modules** (`proprietary/vendor/lib/modules/*.ko`): built from [osberget/kernel_q2q](https://github.com/osberget/kernel_q2q)

## Local modifications / patches

- `proprietary/vendor/etc/mixer_paths.xml`: audio routing fixes
- `proprietary/vendor/lib64/hw/com.qti.chi.override.so`: patched for 60 fps sensor mode / 4:3 override
- `proprietary/vendor/lib64/hw/camera.qcom.so`: bypassed package gate for `recordingMaxFps`
- `proprietary/vendor/lib64/camera/components/com.qti.node.sbi.so`: patched `vcnt=8, vdly=5` for 4000x2252 (4K 60 fps)

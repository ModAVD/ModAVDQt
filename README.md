# ModAVDQt

ModAVD 窗口程序（fishtank）和经典引擎动态链接的 Qt 6.5.3 的对应源码。Qt 按 LGPL-3.0 发布，这里提供它的源码。

源码放在 Release 附件里：download.qt.io 官方归档的 8 个子模块源码包，原样未改，SHA-256 与 download.qt.io 公布的一致。

- qtbase、qtdeclarative、qtimageformats、qtpositioning、qtsvg、qtwebchannel、qtwebengine、qtwebsockets
- 校验和见附件 `SHA256SUMS.txt`

ModAVD 用的 Qt 二进制是 AOSP `prebuilts/android-emulator-build/qt` 里 Google 编好的 Qt 6.5.3，构建脚本见 ModAVD 源码包里 `external-qemu` 的 `android/build/python/aemu/prebuilts/qt.py`。

---

Corresponding source for Qt 6.5.3, which the ModAVD window program (fishtank) and the Classic engine link dynamically. Qt is distributed under LGPL-3.0; this repository provides its source.

The source is attached to the Release: the 8 official module source archives from download.qt.io, unmodified, with SHA-256 matching what download.qt.io publishes.

- qtbase, qtdeclarative, qtimageformats, qtpositioning, qtsvg, qtwebchannel, qtwebengine, qtwebsockets
- Checksums are in the attached `SHA256SUMS.txt`

The Qt binaries used by ModAVD are Google's Qt 6.5.3 build from AOSP `prebuilts/android-emulator-build/qt`; the build script is `android/build/python/aemu/prebuilts/qt.py` in `external-qemu` in the ModAVD source archive.

---
title: Choosing the Right ABI Variant for an Android APK
slug: android-apk-abi
date: 2026-09-26
description: What arm64-v8a, armeabi-v7a, x86_64 and universal APKs mean, and which one to download for your device.
tags:
  - android
  - apk
  - abi
  - arm64
categories:
  - android
---

Downloading an Android app from GitHub Releases usually presents four files: `app-arm64-v8a-release.apk`, `app-armeabi-v7a-release.apk`, `app-x86_64-release.apk` and `app-release.apk`. Each targets a different CPU architecture (ABI). Pick the wrong one and the install either fails outright or wastes space on native code your device never runs.

## What the four files are

| File                          | CPU architecture | Devices                                    | Notes                                                          |
| :---------------------------- | :--------------- | :----------------------------------------- | :------------------------------------------------------------- |
| `app-arm64-v8a-release.apk`   | `arm64-v8a`   | Mainstream Android phones and tablets since 2015 | 64-bit ARM; the current default and the fastest option      |
| `app-armeabi-v7a-release.apk` | `armeabi-v7a` | Pre-2015 devices and low-end entry models  | 32-bit ARM; 64-bit devices can run it, but not natively         |
| `app-x86_64-release.apk`      | `x86_64`      | Android emulators, Intel tablets, Chromebooks | Practically never needed on a phone                          |
| `app-release.apk`             | Universal     | Any device                                 | Bundles several architectures; best compatibility, largest size |

A few details:

- arm64-v8a covers the overwhelming majority of Android devices released after 2015, including most models from Huawei, Xiaomi, OPPO, vivo and Samsung.
- armeabi-v7a still runs on 64-bit hardware, but without the performance of native 64-bit code.
- x86_64 exists mainly for Android emulators on a PC (MuMu, BlueStacks, Nox and similar); ordinary phone users never need it.
- A universal APK — also called a fat APK — packages arm64-v8a, armeabi-v7a and other variants together, which is why it is the largest.

## How to choose

In order of preference:

1. Try `app-arm64-v8a-release.apk` first. Almost every phone bought in the last five to seven years uses this architecture, and it gives you both the best performance and full native support.
2. Fall back to `app-armeabi-v7a-release.apk` if the arm64 build refuses to install with a message like "app not compatible with your device" — that usually means the device is an older 32-bit model.
3. Pick `app-release.apk` when you are unsure. The universal build will install, at the cost of a noticeably larger file.
4. Use `app-x86_64-release.apk` only for emulators. Skip it entirely on a phone.

## Conclusion

Downloading `app-arm64-v8a-release.apk` is the right call about 99% of the time; if it fails to install, switch to armeabi-v7a or the universal build. To confirm your device's ABI, run `adb shell getprop ro.product.cpu.abi`.

## References

- [Before You Start Programming](before-programming.md): how to layer a development environment
- [Windows Development Environment](../windows/dev-env-map.md): a map of the Windows toolchain

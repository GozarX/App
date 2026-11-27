# GozarX for Android

Official Android releases for [GozarX](https://gozarx.net).

[![Latest Release](https://img.shields.io/github/v/release/GozarX/App?label=Latest&color=2563eb&labelColor=1e293b)](https://github.com/GozarX/App/releases/latest)
[![Android](https://img.shields.io/badge/Android-7.0%2B-16a34a?labelColor=1e293b)](#download)

<p>
  <a href="https://github.com/GozarX/App/releases/latest/download/GozarX.apk">
    <img src="https://img.shields.io/badge/Download-GozarX.apk-2563eb?style=for-the-badge&logo=android&logoColor=white&labelColor=1e293b" alt="Download GozarX.apk">
  </a>
</p>

[Website](https://gozarx.net) · [Releases](https://github.com/GozarX/App/releases) · [Verification](#verification) · [فارسی](#fa)

---

## Download

For most Android phones, download the universal APK:

- **[`GozarX.apk`](https://github.com/GozarX/App/releases/latest/download/GozarX.apk)** — Universal build (`arm64-v8a` + `armeabi-v7a`, recommended)

Additional builds and checksums are published on the [latest release page](https://github.com/GozarX/App/releases/latest):

| File | Target |
| --- | --- |
| **`GozarX.apk`** | All Android phones (64-bit & 32-bit) |
| `gozarx-arm64-v8a.apk` | 64-bit ARM devices (in-app updates) |
| `gozarx-armeabi-v7a.apk` | Older 32-bit ARM devices |
| `gozarx-x86_64.apk` | Emulators & Chromebooks |
| `SHA256SUMS` | SHA-256 checksums |
| `latest.json` | Update manifest |

## Installation & Updates

1. Download and open **`GozarX.apk`**.
2. If prompted by Android, allow **Install unknown apps** for your browser or file manager.
3. Updates install directly over the existing version — no need to uninstall first. The app also checks for verified updates automatically.

## Verification

Verify file integrity using `SHA256SUMS` from the release page:

```bash
sha256sum --check --ignore-missing SHA256SUMS
```

Verify the APK signing certificate:

```bash
apksigner verify --print-certs GozarX.apk
```

Expected SHA-256 signing certificate fingerprint:

```text
3E:EB:83:3D:DE:58:E8:AA:99:64:D7:9D:82:2F:93:BB:20:16:69:A7:AE:71:3D:2D:8C:EC:55:0D:85:B0:8E:61
```

---

<a id="fa"></a>

<div dir="rtl">

## فارسی

[English](#gozarx-for-android) · [وبسایت رسمی](https://gozarx.net) · [انتشارها](https://github.com/GozarX/App/releases)

### دانلود و نصب

برای نصب روی همه گوشی‌های اندروید (اندروید ۷ به بالا، ۶۴ بیتی و ۳۲ بیتی) نسخه جامع را دانلود کنید:

<p>
  <a href="https://github.com/GozarX/App/releases/latest/download/GozarX.apk">
    <img src="https://img.shields.io/badge/Download-GozarX.apk-2563eb?style=for-the-badge&logo=android&logoColor=white&labelColor=1e293b" alt="دانلود مستقیم GozarX.apk">
  </a>
</p>

1. فایل **`GozarX.apk`** را دانلود و باز کنید.
2. در صورت درخواست اندروید، دسترسی **Install unknown apps (نصب از منابع ناشناس)** را برای مرورگر یا فایل‌منیجر فعال کنید.
3. برای به‌روزرسانی‌های بعدی نیازی به حذف نسخه قبلی نیست؛ اپلیکیشن نسخه جدید و تأییدشده را به‌صورت خودکار داخل برنامه اطلاع می‌دهد.

### سایر فایل‌های هر انتشار

- **`gozarx-arm64-v8a.apk`** — نسخه ۶۴ بیتی (مورد استفاده در به‌روزرسانی درون‌برنامه‌ای)
- **`gozarx-armeabi-v7a.apk`** — نسخه ۳۲ بیتی برای گوشی‌های قدیمی‌تر
- **`gozarx-x86_64.apk`** — برای شبیه‌سازها و کروم‌بوک‌ها
- **`SHA256SUMS`** و **`latest.json`** — فایل‌های بررسی سلامت و مانیفست به‌روزرسانی

</div>

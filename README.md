<a id="gozarx-for-android"></a>

<div align="center">

<a href="https://gozarx.net">
  <img src="assets/logo.svg" width="84" height="84" alt="GozarX">
</a>

# GozarX

Official Android & Windows releases for [GozarX](https://gozarx.net).

<p>
  <a href="https://github.com/GozarX/App/releases/latest/download/GozarX.apk">
    <img src="assets/download-apk.svg" width="256" height="58" alt="Download GozarX.apk">
  </a>
  &nbsp;
  <a href="https://github.com/GozarX/App/releases/latest/download/GozarX-Setup.exe">
    <img src="assets/download-windows.svg" width="256" height="58" alt="Download GozarX-Setup.exe">
  </a>
</p>

[![Latest Release](https://img.shields.io/github/v/release/GozarX/App?label=Latest&color=2563eb&labelColor=1e293b)](https://github.com/GozarX/App/releases/latest)
[![Android](https://img.shields.io/badge/Android-7.0%2B-16a34a?labelColor=1e293b)](#download)
[![Windows](https://img.shields.io/badge/Windows-10%2F11%20x64-0284c7?labelColor=1e293b)](#download)

[Website](https://gozarx.net) · [Releases](https://github.com/GozarX/App/releases) · [Verification](#verification) · [فارسی](#fa)

</div>

---

## Download

Most Android phones only need the universal APK ([**`GozarX.apk`**](https://github.com/GozarX/App/releases/latest/download/GozarX.apk)), and Windows 10/11 (64-bit) PCs only need [**`GozarX-Setup.exe`**](https://github.com/GozarX/App/releases/latest/download/GozarX-Setup.exe). Direct links for all files in the [latest release](https://github.com/GozarX/App/releases/latest):

| File | Target |
| --- | --- |
| [**`GozarX.apk`**](https://github.com/GozarX/App/releases/latest/download/GozarX.apk) | All Android phones — 64-bit & 32-bit (Recommended) |
| [**`GozarX-Setup.exe`**](https://github.com/GozarX/App/releases/latest/download/GozarX-Setup.exe) | Windows 10 & 11 (64-bit) installer (Recommended) |
| [`gozarx-arm64-v8a.apk`](https://github.com/GozarX/App/releases/latest/download/gozarx-arm64-v8a.apk) | 64-bit ARM Android devices (in-app updates) |
| [`gozarx-armeabi-v7a.apk`](https://github.com/GozarX/App/releases/latest/download/gozarx-armeabi-v7a.apk) | Older 32-bit ARM Android devices |
| [`gozarx-x86_64.apk`](https://github.com/GozarX/App/releases/latest/download/gozarx-x86_64.apk) | Android emulators & Chromebooks |
| [`gozarx-win-x64.exe`](https://github.com/GozarX/App/releases/latest/download/gozarx-win-x64.exe) | Windows 64-bit installer (in-app updates) |
| [`SHA256SUMS`](https://github.com/GozarX/App/releases/latest/download/SHA256SUMS) | SHA-256 checksums (Android & Windows) |
| [`latest.json`](https://github.com/GozarX/App/releases/latest/download/latest.json) | Android update manifest |
| [`latest-windows.json`](https://github.com/GozarX/App/releases/latest/download/latest-windows.json) | Windows signed update manifest |

## Installation & Updates

### Android

1. Download and open **`GozarX.apk`**.
2. If prompted by Android, allow **Install unknown apps** for your browser or file manager.
3. Updates install directly over the existing version — no need to uninstall first. The app also checks for verified updates automatically.

### Windows (10 & 11, 64-bit)

1. Download and run **`GozarX-Setup.exe`**.
2. If Windows Defender SmartScreen displays *"Windows protected your PC"*, verify the file's SHA-256 against `SHA256SUMS`, then click **More info** → **Run anyway**.
3. The installer configures the background VPN service once during setup so daily connections work without UAC prompts. In-app updates are cryptographically verified before installing.

## Verification

Verify file integrity using `SHA256SUMS` from the release page:

```bash
sha256sum --check --ignore-missing SHA256SUMS
```

On Windows PowerShell:

```powershell
Get-FileHash .\GozarX-Setup.exe -Algorithm SHA256
```

Verify the Android APK signing certificate:

```bash
apksigner verify --print-certs GozarX.apk
```

Expected Android SHA-256 signing certificate fingerprint:

```text
3E:EB:83:3D:DE:58:E8:AA:99:64:D7:9D:82:2F:93:BB:20:16:69:A7:AE:71:3D:2D:8C:EC:55:0D:85:B0:8E:61
```

Expected Windows Ed25519 release manifest public key:

```text
gxwpub1.bhxXcg2FSk_4hqucWsRnQvNROjMKDLcxKJMLjEmpHuw
```

---

<a id="fa"></a>

<div dir="rtl">

## فارسی

[English](#gozarx) · [وبسایت رسمی](https://gozarx.net) · [انتشارها](https://github.com/GozarX/App/releases)

### دانلود و نصب

آخرین نسخه رسمی گذرایکس برای **اندروید** (اندروید ۷ به بالا، ۶۴ و ۳۲ بیتی) و **ویندوز** (ویندوز ۱۰ و ۱۱، ۶۴ بیتی):

<p>
  <a href="https://github.com/GozarX/App/releases/latest/download/GozarX.apk">
    <img src="assets/download-apk.svg" width="256" height="58" alt="دانلود مستقیم GozarX.apk">
  </a>
  &nbsp;
  <a href="https://github.com/GozarX/App/releases/latest/download/GozarX-Setup.exe">
    <img src="assets/download-windows.svg" width="256" height="58" alt="دانلود مستقیم GozarX-Setup.exe">
  </a>
</p>

#### نصب روی اندروید

1. فایل **`GozarX.apk`** را دانلود و باز کنید.
2. در صورت درخواست اندروید، دسترسی **Install unknown apps (نصب از منابع ناشناس)** را برای مرورگر یا فایل‌منیجر فعال کنید.
3. برای به‌روزرسانی‌های بعدی نیازی به حذف نسخه قبلی نیست؛ اپلیکیشن نسخه جدید و تأییدشده را به‌صورت خودکار داخل برنامه اطلاع می‌دهد.

#### نصب روی ویندوز (۱۰ و ۱۱ — ۶۴ بیتی)

1. فایل **`GozarX-Setup.exe`** را دانلود و اجرا کنید.
2. اگر پنجره آبی **Windows SmartScreen (Windows protected your PC)** نمایش داده شد، روی **More info** (اطلاعات بیشتر) و سپس **Run anyway** (اجرا به هر حال) کلیک کنید. *(برای اطمینان کامل می‌توانید هش SHA-256 فایل را با `SHA256SUMS` صفحه انتشار تطبیق دهید.)*
3. در پایان نصب، سرویس اتصال گذرایکس به‌طور خودکار نصب می‌شود تا در استفاده روزمره نیازی به تایید UAC نباشد. به‌روزرسانی‌های بعدی نیز با بررسی امضای دیجیتال به‌صورت خودکار داخل برنامه انجام می‌شوند.

### سایر فایل‌های هر انتشار

- [**`gozarx-arm64-v8a.apk`**](https://github.com/GozarX/App/releases/latest/download/gozarx-arm64-v8a.apk) — نسخه ۶۴ بیتی اندروید (مورد استفاده در به‌روزرسانی درون‌برنامه‌ای)
- [**`gozarx-armeabi-v7a.apk`**](https://github.com/GozarX/App/releases/latest/download/gozarx-armeabi-v7a.apk) — نسخه ۳۲ بیتی برای گوشی‌های قدیمی‌تر
- [**`gozarx-x86_64.apk`**](https://github.com/GozarX/App/releases/latest/download/gozarx-x86_64.apk) — برای شبیه‌سازها و کروم‌بوک‌ها
- [**`gozarx-win-x64.exe`**](https://github.com/GozarX/App/releases/latest/download/gozarx-win-x64.exe) — فایل نصب ۶۴ بیتی ویندوز (مورد استفاده در به‌روزرسانی درون‌برنامه‌ای)
- [**`SHA256SUMS`**](https://github.com/GozarX/App/releases/latest/download/SHA256SUMS)، [**`latest.json`**](https://github.com/GozarX/App/releases/latest/download/latest.json) و [**`latest-windows.json`**](https://github.com/GozarX/App/releases/latest/download/latest-windows.json) — فایل‌های بررسی سلامت و مانیفست‌های به‌روزرسانی

</div>

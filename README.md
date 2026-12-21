# Android Studio Hardware Profiles Collection

[![Profiles Count](https://img.shields.io/badge/Hardware%20Profiles-579-brightgreen.svg)]()
[![Supported Brands](https://img.shields.io/badge/Brands-17%20Series-blue.svg)]()
[![Android Studio Compatible](https://img.shields.io/badge/Android%20Studio-Hedgehog%20%7C%20Iguana%20%7C%20Jellyfish%20%7C%20Koala-orange.svg)]()

> **Stop guessing layout behavior.** Test your Android apps on **579 real-world device hardware profiles**—from flagship tablets and foldables (Main & Cover screens) to entry-level smartphones—directly inside Android Studio.

---

## Why Use Custom Hardware Profiles?

Default Android Studio emulators only offer generic reference devices (like Pixel 8 or generic tablets). But in the real world, users run your app on diverse aspect ratios, custom screen densities, and specific tablet or foldable screen sizes.

With this collection, you can:
- **Eliminate Layout Bugs**: Verify Jetpack Compose and XML layouts on exact screen sizes (e.g., Samsung Galaxy Z Fold8 Ultra, Z TriFold, Galaxy Tab S11 Ultra, Pixel Fold, Xiaomi 15, iQOO 12, etc.).
- **Test Foldable Cover & Main Screens**: Cover Screen (folded) vs Main Screen (unfolded) profiles for Samsung Galaxy Z Fold/Flip series & Pixel Fold.
- **Test Exact Screen Densities & Breakpoints**: Accurate `xdpi`, `ydpi`, screen sizes (`large`, `xlarge`), and density buckets (`mdpi`, `hdpi`, `xhdpi`, `xxhdpi`, `xxxhdpi`).
- **Save Hardware Costs**: Test responsive UIs for 570+ popular market devices without spending thousands on physical test devices.
- **Instant 1-Click Setup**: Import XML profiles directly into Android Studio's Device Manager in under 30 seconds.

---

## Quick Start Guide

Importing these hardware profiles into Android Studio is fast and straightforward:

### Method 1: Via Android Studio Device Manager UI (Recommended)

```
Android Studio ➔ Device Manager ➔ Hardware Profiles ➔ Import Hardware Profiles
```

1. **Download/Clone** this repository:
   ```bash
   git clone https://github.com/Wildanafian/android-hardware-profiles.git
   ```
2. Open **Android Studio**.
3. Open **Device Manager** (*Tools ➔ Device Manager* or the side panel).
4. Select the **Hardware Profiles** tab at the top.
5. Click **Import Hardware Profiles** (or the import icon).
6. Navigate to the cloned folder, open any brand directory (e.g., `samsung series/galaxy z series`), and select the desired `.xml` profile(s).
7. Click **Create Virtual Device**, select your newly imported device profile, choose an Android System Image (API Level), and launch your emulator.

---

## Included Device Series (579 Profiles)

This repository organizes hardware profiles into dedicated brand folders and sub-series:

| Brand / Series | Sub-Series | Description & Key Devices Included |
| :--- | :--- | :--- |
| **`samsung series`** | `galaxy z series`<br>`galaxy tab series`<br>`galaxy s series`<br>`galaxy a series`<br>`galaxy note series` | **Samsung Galaxy Lineup**:<br>• **Z Series (Foldables/Flips)**: Z Fold8 Ultra/8/7/6/5/4/3/2 (Main & Cover screens), Z Flip8/7/7 FE/6/5/4/3, Z TriFold, Galaxy Fold.<br>• **Tabs**: Tab S11 Ultra, Tab S10+, Tab S9/FE, Tab A9/A9+, Tab Active5, Tab S8/S7, etc.<br>• **S Series**: Flagship phones (S24 Ultra, S23, S22, FE series).<br>• **A Series**: Popular mid-range smartphones (A55, A54, A35, A15, A05, etc.).<br>• **Note Series**: Galaxy Note lineup. |
| **`google pixel series`** | `pixel flagship series`<br>`pixel a series`<br>`pixel fold series`<br>`pixel tablet series` | **Google Pixel**: Pixel 11/10/9 series, Pixel 8a, Pixel 7, Pixel 6, Pixel Fold / 9 Pro Fold / 10 Pro Fold (Main & Cover screen), Pixel Tablet. |
| **`xiaomi series`** | `xiaomi flagship series`<br>`redmi series`<br>`poco series` | **Xiaomi / Redmi / POCO**: Xiaomi 15/14/13/12/11 series, Redmi Note 14/13/12/11, POCO F8 Ultra/F6 Pro/F6/F5/X6/M6/C65. |
| **`vivo and iqoo series`**| `vivo x series`<br>`vivo v series`<br>`vivo y and t series`<br>`iqoo series` | **Vivo & iQOO**: Vivo X100, V30/V29/V27, Y200/Y100, T2x, and iQOO 12/Neo 8/Neo 7/Z9/Z7 gaming series. |
| **`oneplus series`** | `oneplus flagship series`<br>`oneplus nord series` | **OnePlus**: OnePlus 13/12/11/10/9/8 series and Nord 4/3/2/CE series. |
| **`motorola series`** | `edge series`<br>`moto g series`<br>`razr series` | **Motorola**: Moto Edge 60/50/40/30 series, Moto G series and Razr foldables. |
| **`oppo series`** | `find series`<br>`reno series`<br>`a series` | **OPPO**: Find X7 Ultra, Reno 10/9/8 Pro, and A78/A58 series. |
| **`realme series`** | `gt series`<br>`number and narzo series` | **Realme**: GT 6T/5 Pro, Realme 11 Pro+/10, Narzo 60, C55. |
| **`tecno series`** | `camon series`<br>`pova and spark series` | **Tecno**: Camon 30 Pro/20 Premier, Pova 6 Pro 5G, Spark 20 Pro 5G. |
| **`infinix series`** | `gt and zero series`<br>`note and hot series` | **Infinix**: GT 20 Pro, Note 40/30 series, Hot 40 Pro. |
| **`zte series`** | `nubia redmagic series`<br>`axon series` | **ZTE / Nubia**: RedMagic 9 Pro/8 Pro gaming devices, Axon 50 Ultra, Z60 Ultra. |
| **`asus series`** | `rog phone series`<br>`zenfone series` | **ASUS**: ROG Phone 8/7 gaming series & Zenfone 10. |
| **`honor series`** | — | **Honor**: Magic series (including Magic V foldables and Magic V Flip with cover screens), 200/300 series, X-series smartphones and Pads. |
| **`huawei series`** | `mate series`<br>`matepad series`<br>`nova series`<br>`pura series` | **Huawei**: Mate, MatePad, Nova and Pura lineups. |
| **`nokia series`** | — | **Nokia**: G-series, X-series, and classic smart devices. |
| **`nothing series`** | — | **Nothing**: Nothing Phone (1), Phone (2), and Phone (2a). |
| **`sony series`** | — | **Sony**: Xperia 1, Xperia 5, and Xperia 10 series. |

---

## XML Hardware Profile Structure

Each `.xml` profile defines accurate hardware parameters compliant with the Android SDK Device Schema (`http://schemas.android.com/sdk/devices/10`):

```xml
<d:device>
  <d:name>Galaxy Z Fold8 Ultra</d:name>
  <d:manufacturer>User</d:manufacturer>
  <d:hardware>
    <d:screen>
      <d:screen-size>large</d:screen-size>
      <d:diagonal-length>8.00</d:diagonal-length>
      <d:pixel-density>xxhdpi</d:pixel-density>
      <d:dimensions>
        <d:x-dimension>2256</d:x-dimension>
        <d:y-dimension>2504</d:y-dimension>
      </d:dimensions>
      <d:xdpi>422.00</d:xdpi>
      <d:ydpi>422.00</d:ydpi>
    </d:screen>
    <d:ram unit="GiB">8</d:ram>
    <!-- Multi-touch, ABI support, sensors, keyboard states, etc. -->
  </d:hardware>
</d:device>
```

---

## Best Practices for App Layout Testing

1. **Foldable & Tablet Breakpoint Validation**: Test `sw600dp` and `sw720dp` layout qualifiers using the `samsung series/galaxy z series` and `galaxy tab series` profiles.
2. **Multi-Window & Split Screen**: Verify landscape/portrait transitions and side-by-side app resizing.
3. **Jetpack Compose Preview**: Use device profiles to match `@Preview(device = ...)` specs for accurate UI rendering during development.

---

## Panduan Ringkas (Bahasa Indonesia)

Jika Anda ingin menguji tata letak (*layout*) aplikasi Android pada berbagai tipe perangkat nyata tanpa harus membeli HP/Tablet fisik:

1. **Download/Clone** repository ini.
2. Buka **Android Studio** ➔ **Device Manager** ➔ Tab **Hardware Profiles**.
3. Klik **Import Hardware Profiles** dan pilih file `.xml` dari folder merek yang Anda inginkan (misalnya `samsung series/galaxy z series`).
4. Buat **Virtual Device (AVD)** baru menggunakan hardware profile yang baru di-import tersebut.

---

## Contributing & Requesting New Profiles

Missing a specific phone or tablet profile?
- **Request a Profile**: [Open an Issue](https://github.com/YOUR_USERNAME/android-hardware-profiles/issues/new) with the device model name and screen specs.
- **Submit a PR**: Contributions are welcome! Simply export your device profile `.xml` from Android Studio and place it in the corresponding brand folder.

---

## Show Your Support

If this repository saves you development time and helps catch UI bugs before production, please give it a **Star**! It helps other Android developers find this resource.

---

## License

This project is open-source under the [MIT License](LICENSE). Feel free to use, modify, and distribute these hardware profiles in your commercial or personal projects.

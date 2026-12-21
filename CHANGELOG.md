# Changelog

All notable changes to this collection are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

If you imported a profile listed under **Changed**, delete the old one in Android Studio (Device Manager ➔ Hardware Profiles) and import it again to pick up the corrected values.

## [1.0.2]

### Added

316 new profiles, bringing the collection to 579 profiles across 17 brands.

| Brand | New | Where |
| :--- | ---: | :--- |
| Huawei (new brand) | 41 | `mate series` 17, `nova series` 11, `pura series` 7, `matepad series` 6 |
| Vivo & iQOO | 79 | `vivo y and t series` 27, `vivo v series` 20, `iqoo series` 18, `vivo x series` 14 |
| Xiaomi, Redmi & POCO | 51 | `redmi series` 21, `xiaomi flagship series` 17, `poco series` 13 |
| OPPO | 47 | `a series` 18, `reno series` 18, `find series` 11 |
| Motorola | 39 | `moto g series` 18, `razr series` 11 (new), `edge series` 10 |
| Honor | 31 | Magic 6/7, Magic V2/V3/Vs3/V Flip with cover screens, 200/300, X-series and Pads |
| Google Pixel | 16 | `pixel flagship series` 7, `pixel fold series` 6, `pixel a series` 2, `pixel tablet series` 1 (new) |
| Samsung | 13 | `galaxy note series` 8 (new), `galaxy a series` 2, `galaxy tab series` 2, `galaxy s series` 1 |

### Changed

Display values were adjusted to match, or come close to, the real devices. The changes cover screen size, diagonal length, density bucket, screen ratio and resolution, and the Play Store flag where it was missing. 222 profiles changed.

| Brand | Profiles changed |
| :--- | ---: |
| Samsung | 139 (`galaxy a` 42, `galaxy tab` 37, `galaxy s` 35, `galaxy z` 25) |
| Xiaomi, Redmi & POCO | 28 |
| Vivo & iQOO | 15 |
| Google Pixel | 14 |
| Motorola | 8 |
| Honor | 6 |
| OPPO | 6 |

Example: Google Pixel 6a diagonal changed from 6.27" to 6.10", density from `xxhdpi` to `420dpi`, and screen ratio from `notlong` to `long`.

### Renamed

- `Xiaomi_Redmi_Note_13_Pro_Profile.xml` is now `Xiaomi_Redmi_Note_13_Pro_4G_Profile.xml`. The file name now shows the 4G variant, and the 5G and Plus variants have their own files.

### Documentation

- README profile and brand counts now match the repository (579 profiles, 17 brands).
- README series table now lists Huawei and the new Pixel Tablet, Razr and Galaxy Note sub-series.

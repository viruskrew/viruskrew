<h1 align="center">🗝️ Room 0</h1>
<p align="center"><strong>AcidCooKie</strong> · Android, radio and the things I build after midnight.</p>
<p align="center">
  <a href="https://github.com/viruskrew/CellScope">CellScope</a>　·　
  <a href="https://github.com/viruskrew/AirScanner">AirScanner</a>　·　
  <a href="https://github.com/KaraZajac/KAT-Mobile">KAT-Mobile</a>　·　
  <a href="https://github.com/KaraZajac/KAT-Mobile/tree/main/companion">Pocket Remote</a>
</p>

I build tools that let me take a radio receiver away from my desk. Most of them started with a question I wanted to answer with a phone in one hand and an antenna in the other.

## <img src="https://raw.githubusercontent.com/viruskrew/CellScope/main/docs/images/cellscope-icon.svg" width="36" alt=""> CellScope　·　Android + HackRF One

<a href="https://github.com/viruskrew/CellScope"><img src="https://raw.githubusercontent.com/viruskrew/CellScope/main/docs/images/cellscope.png" width="100%" alt="CellScope portable RF analyzer for Android and HackRF One"></a>

**Where in the room does the signal get stronger?** I mark a reading at the door, walk a few steps and watch the level change. CellScope measures radio energy, so a peak is a clue about where to look. It can’t tell me which device made it.

- **Hunt** scans the bands I choose. **Dual** alternates between two frequencies so I can follow both on one screen.
- **Auto gain** steps down when the receiver clips and eases back up after sustained weak readings.
- **Capture** saves a snapshot and the receiver settings so I can repeat the measurement and compare results.

[Download the Android APK](https://github.com/viruskrew/CellScope/releases/latest) · [See live screenshots](https://github.com/viruskrew/CellScope#gallery) · [Read the field guide](https://github.com/viruskrew/CellScope#field-guide)

## <img src="https://raw.githubusercontent.com/viruskrew/AirScanner/main/android/res/mipmap-xxxhdpi/ic_airscanner.png" width="36" alt=""> AirScanner　·　Android + XIAO ESP32-C3

<a href="https://github.com/viruskrew/AirScanner"><img src="https://raw.githubusercontent.com/viruskrew/AirScanner/main/docs/images/airscanner-hero.jpg" width="100%" alt="AirScanner handheld setup with an Android phone and an external XIAO ESP32-C3 scanner"></a>

**What if I already know which Bluetooth device I’m looking for?** AirScanner lets me select a nearby BLE advertiser and follow its signal strength on a meter or a scrolling trace. A XIAO ESP32-C3 sends readings over USB OTG, so I can move the antenna independently of the phone.

[Download the Android APK](https://github.com/viruskrew/AirScanner/releases/latest) · [Build the probe](https://github.com/viruskrew/AirScanner#build-the-handheld-probe) · [Browse the source](https://github.com/viruskrew/AirScanner)

## <img src="https://raw.githubusercontent.com/viruskrew/CellScope/main/docs/images/kat-mobile.svg" width="36" alt=""> KAT-Mobile　·　Android

A little LED remote got me thinking about what happens after a signal disappears from the screen. Could I find the first press again and compare it with the next one? I wrote the original Android app, and in 1.38.0 I added a searchable signal library, side-by-side waveforms and saved I/Q analyses.

[Explore KAT-Mobile](https://github.com/KaraZajac/KAT-Mobile) · [See my contribution](https://github.com/KaraZajac/KAT-Mobile/pull/3)

### KAT Pocket Remote　·　Flipper Zero

I built [Pocket Remote](https://github.com/KaraZajac/KAT-Mobile/tree/main/companion) to use my Flipper as the receiver and watch signals arrive on Android over Bluetooth. The companion folder contains the source and builds for supported firmware.

### KAT　·　Desktop

It started with [Kara’s desktop toolkit](https://github.com/KaraZajac/KAT), which I adapted for Android. A big hello to [@KaraZajac](https://github.com/KaraZajac) 👋


## Contact

[![Open Discord profile](https://img.shields.io/badge/Discord-Open%20profile-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.com/users/1440123741920166020)

On Discord I'm `acid__cookie`.

---

<p align="center"><em>I left the key inside. Someone locked the door behind me.</em></p>

<p align="center"><img src="https://komarev.com/ghpvc/?username=viruskrew&amp;label=Room%200%20views&amp;color=555555&amp;style=flat" alt="Room 0 views"></p>

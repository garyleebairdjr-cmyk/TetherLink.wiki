# Getting Started

## 1. The computer
**Ubuntu or Debian (64-bit).** Download the `.deb` from the
[releases](https://github.com/garyleebairdjr-cmyk/TetherLink/releases) page, then:

```bash
sudo apt install ./tether-link_0.6.0_amd64.deb
```

The installer asks how to connect (Wi-Fi or Bluetooth) and which port to use, and can open that
port in ufw or firewalld. Change it later under **Settings → Connection**, or with
`sudo dpkg-reconfigure tether-link`.

**Fedora and others:** the `.rpm` or the AppImage (the AppImage cannot open the firewall port
itself; Settings → Connection says what to allow). **Windows and macOS:** installers from the
*Release build* workflow; untested and usually unsigned.

Start **Tether Link** from the applications menu.

## 2. The phone (Android 10 or newer)
There is no store listing yet. Build the debug app and install it over USB:

```bash
cd android
ANDROID_HOME=~/Android/Sdk ./gradlew :app:assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

## 3. Pair
On the computer, follow the pairing steps until it shows a QR code. On the phone, open
**Settings** (the gear at the top of any tab) and tap **Scan code**. Pairing is one time; after
that each side checks the other's identity. Bluetooth pairing is offered too.

## 4. Allow what you want to use
Settings on the phone lists each permission (texts and contacts, calls, notification access,
running in the background) with what it is for. Each is optional; its feature is off until it is
allowed. If Android says a setting is restricted: App info → ⋮ → **Allow restricted settings**.

Next: [[Phone App]] · [[Video Calls]]

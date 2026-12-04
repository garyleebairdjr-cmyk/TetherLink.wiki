# Platforms and Limits

| | Texts and notifications | Calls | Call audio on the computer | Bluetooth | Status |
|---|---|---|---|---|---|
| Ubuntu / Debian | Yes | Yes | Yes | Yes | Tested |
| Fedora and other Linux | Yes | Yes | Yes | Yes | Built, not tested |
| Windows 10/11 | Yes | Yes | No | No | Compiles, not tested |
| macOS 11+ | Yes | Yes | No | No | Compiles, not tested |
| Android 10+ (phone) | | | | | Tested; no store listing yet |
| iPhone | | | | | **Coming**, not built yet |

## iPhone
An iPhone version is coming. It is not built yet and has no date. iOS gives apps no access to
texts, the call log, answering calls or other apps' notifications, so it will do less than
Android; app-to-app video calls and screen sharing are possible. Until it exists, iPhone users
cannot use Tether Link or be called. Details: [IOS.md](https://github.com/garyleebairdjr-cmyk/TetherLink/blob/main/docs/IOS.md).

## Some limits worth knowing
- Tether Link is not the default texting or phone app: RCS replies go through Google Messages'
  notification; ordinary calls are handled by the Phone app.
- Video and audio calls need Tether Link at both ends.
- A call rings only while Tether Link runs on the device called.
- Some apps (banking, paid video) show as a black rectangle when shared.

The full list: [LIMITS.md](https://github.com/garyleebairdjr-cmyk/TetherLink/blob/main/docs/LIMITS.md).

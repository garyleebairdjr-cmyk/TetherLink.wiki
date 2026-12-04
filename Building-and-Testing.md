# Building and Testing

```bash
./scripts/test.sh          # Rust, Node, and the Android protocol tests
./scripts/build-deb.sh     # Ubuntu package in dist/
./scripts/build-linux.sh   # .deb, AppImage and .rpm
./scripts/screenshots.sh   # every screenshot, from demo mode, then the scrub check
```

`test.sh` needs Rust, Node, a JDK 17 or newer, and the Android SDK. No phone is required.

**Demo mode** shows a fictional phone from `demo/fixture.json` and touches nothing real:
`tetherlink --demo` on the desktop; on Android (debug builds)
`adb shell am start -S -n link.tether.app/.MainActivity --es demo chats` (scenes are listed in
`Demo.kt`).

Test data is always fictional: numbers 555-0100 to 555-0199, addresses at example.com, IPs from the
documentation ranges.

More: [TESTING.md](https://github.com/garyleebairdjr-cmyk/TetherLink/blob/main/docs/TESTING.md) · [PROTOCOL.md](https://github.com/garyleebairdjr-cmyk/TetherLink/blob/main/docs/PROTOCOL.md) · [README](https://github.com/garyleebairdjr-cmyk/TetherLink/blob/main/README.md#build-and-test)

# Troubleshooting

**The phone and computer do not connect over Wi-Fi.** Both must be on the same network, and the
computer's firewall must allow the port chosen at install (Settings → Connection checks it).

**Video calls do not connect between computers.** Others reach a computer on TCP 47111 and UDP
47200 to 47299; open them in the firewall, or use a TURN relay ([[Self-Hosting Servers]]).

**Callers hear an echo** on calls through the computer's speakers and microphone. Use headphones,
try Echo reduction Strong, or turn the speakers down.

**Notifications do not appear on the phone's tab.** Give Tether Link Notification access (Settings
on the phone). If Android calls it a restricted setting: App info → ⋮ → Allow restricted settings.

**A reply to a notification says it is no longer available.** The app withdrew its reply when the
notification went; open the chat instead.

**A server group call never shows as connected** on the hosting computer (seen in 2 of 7 test
runs). Hang up and call again.

**The window aborts when started from a terminal.** A terminal from a snap (such as VS Code's)
can cause it; start Tether Link from the applications menu.

Report a problem: [Issues](https://github.com/garyleebairdjr-cmyk/TetherLink/issues). Never post
real phone numbers, messages or screenshots of a real phone.

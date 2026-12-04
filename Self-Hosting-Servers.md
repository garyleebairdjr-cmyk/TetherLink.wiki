# Self-Hosting Servers

On the same network, calls need no server. Across the internet you can run your own:

| Server | What it is for |
|---|---|
| **STUN** | Lets each device learn its public address |
| **TURN relay** (coturn) | Carries the call when a direct path is blocked; "Calls only through the relay" hides your address from the other person |
| **Signaling** (`tetherlink-signal`) | Lets two devices ring each other when neither can reach the other |
| **Group-call server** (`tetherlink-signal --sfu`) | Up to 8 people; it forwards frames it cannot read (end-to-end encrypted) |

None is set by default, and Tether Link runs no servers of its own. Configuration examples use
placeholders such as `CHANGE_ME`; keep real passwords out of files you share.

Step-by-step, firewall ports, and what was tested: [VIDEO_SELFHOST.md](https://github.com/garyleebairdjr-cmyk/TetherLink/blob/main/docs/VIDEO_SELFHOST.md).
What each server can see: [VIDEO_PRIVACY.md](https://github.com/garyleebairdjr-cmyk/TetherLink/blob/main/docs/VIDEO_PRIVACY.md).

# Video Calls (beta)

**Both people must have Tether Link.** A call goes from one Tether Link to another: phone to phone,
that means Tether Link installed on both Android phones; a computer running Tether Link works too.
It does not call ordinary phone numbers, FaceTime or WhatsApp, and iPhone users cannot be called
until the iPhone version exists.

1. **Add a contact.** Both people open Video → Add contact and scan the QR code or compare a
   6-digit code. Only paired contacts can call you.
2. **Call.** On the same network nothing else is needed: the devices talk directly. Video,
   audio-only, mute, camera off, front and back camera, and Call details.
3. **Across the internet** the devices need a STUN server, a TURN relay behind strict networks,
   and a signaling server to ring each other. None is set by default; run your own:
   [[Self-Hosting Servers]].
4. **Share a screen** both ways: a window or the whole screen from the computer, the phone's
   screen from Android. View-only; you can zoom and pan on the phone.
5. **Group calls**: up to 4 people directly, up to 8 through your own group-call server, with
   invite links, a waiting room, chat and raised hands. Phones join server calls; only a computer
   hosts one.

Calls are encrypted end to end. A call rings only while Tether Link runs on the device called
(there is no push service).

More: [README video section](https://github.com/garyleebairdjr-cmyk/TetherLink/blob/main/README.md#video-calls-beta) · [VIDEO_PRIVACY.md](https://github.com/garyleebairdjr-cmyk/TetherLink/blob/main/docs/VIDEO_PRIVACY.md) · [LIMITS.md](https://github.com/garyleebairdjr-cmyk/TetherLink/blob/main/docs/LIMITS.md)

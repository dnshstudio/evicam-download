<p align="center">
  <img src="assets/hero.webp" alt="EviCam: a feather made of fine slats opens on a camera lens with an orange ring. Your phone is your webcam. Free for Windows 11 and Android." width="100%">
</p>

<h1 align="center">EviCam: use your Android phone as a webcam for your PC</h1>

<p align="center">
  <a href="https://github.com/dnshstudio/evicam-download/releases/latest/download/EviCam-Setup.exe"><img src="assets/download-windows.png" alt="Download EviCam for Windows 11" width="300"></a>
  &nbsp;&nbsp;
  <a href="https://github.com/dnshstudio/evicam-download/releases/latest/download/EviCam.apk"><img src="assets/download-android.png" alt="Download EviCam for Android" width="300"></a>
</p>

<p align="center"><b>You need both</b>: one on the computer, one on the phone. Free. No account.</p>

The camera in your phone is usually far better than the one in your laptop. EviCam makes it the webcam of your
Windows 11 computer, over your own Wi-Fi. No cable, no cloud, no ads. The picture and your voice go straight from
your phone to your computer, encrypted.

## Set it up in three steps

<p align="center">
  <img src="assets/steps.png" alt="Three screens of the EviCam phone app: the camera is off and the eye is closed; the phone and the computer show the same four digits; the camera is on and the eye is open." width="100%">
</p>

1. **Install both.** Run `EviCam-Setup.exe` on the computer. Open `EviCam.apk` on the phone.
2. **Pair once.** Open EviCam on both. Scan the code on the computer with the phone. If both show the same four
   digits, choose **Same number, connect** on the computer.
3. **Start.** Tap **Start camera** on the phone. In your call app, choose the camera **EviCam**.

## On your computer

<p align="center">
  <img src="assets/computer.png" alt="The EviCam window on Windows with a live test picture and its controls." width="100%">
</p>

- Change between the front and rear camera, mute yourself or cover the picture, without touching the phone.
- Take a break with a break screen. Pause, stop, and connect again.
- Zoom, set the light, blur the room behind you, or let the picture follow your face.
- Record to a folder you choose.
- The phone app speaks English and Hindi.

## Only you can open it

- **Only the phone can turn the camera on.** The computer can ask, never start it.
- The eye shows the truth: closed when nobody can see you, **orange** while the camera is on.
- Encrypted from phone to computer, on your local network. Nothing is sent to DNSH Studio.
- No account, no advertising, no tracking. [Privacy policy](PRIVACY.md) · [Terms](TERMS.md) · [Licence](LICENSE) · [Open-source parts](legal/licences.txt)

## Before you download

- **Computer:** Windows 11, 64 bit, Intel or AMD.
- **Phone:** Android 10 or newer.
- **Network:** both on the same Wi-Fi, or the computer on the phone's hotspot. Guest networks often block this.
- **Picture:** your apps get a 720p HD camera.
- **Your voice in calls:** also needs [VB-CABLE](https://vb-audio.com/Cable), a free program by VB-Audio. The
  picture works without it.
- **The EviCam sign:** a small sign passes across your picture about every 25 seconds. It cannot be turned off.

## Questions

### Can I use my Android phone as a webcam for my Windows PC?
Yes. Install EviCam on the computer and on the phone, scan the code once, and your computer has a camera called
**EviCam**. Choose it in your call or recording app.

### Is EviCam free?
Yes. There is nothing to buy, no subscription, no account and no advertising.

### Do I need a USB cable?
No. EviCam works over Wi-Fi, or over your phone's hotspot.

### Does my video go over the internet?
No. It goes from your phone to your computer on your local network, encrypted. What your call app does with the
picture afterwards is up to that app.

### Which apps can use it?
It is a normal Windows camera, so apps that let you choose a camera should list it. So far we have checked an earlier build in
OBS Studio and Chrome, with a test picture. Zoom, Teams and others are not checked by us yet.

### Does it work with an iPhone, a Mac or Windows 10?
No. Android phones and Windows 11 only.

### Why does Windows say "Windows protected your PC"?
The Windows setup is not code-signed yet, so Windows cannot tell who made it. Check that your file is ours (below),
then choose **More info** and **Run anyway**.

### Why does my phone ask before installing?
EviCam is not in an app store yet. Android asks you to allow your browser or file app to install it, once.

### How do I know my download is genuine?
Each [release](https://github.com/dnshstudio/evicam-download/releases/latest) lists the SHA-256 of both files. On Windows:

```powershell
Get-FileHash .\EviCam-Setup.exe
```

The Android app is signed by `CN=DNSH Studio`. Its certificate's SHA-256 is
`D3:6C:9D:0B:5F:75:8E:74:3F:10:02:D0:57:22:44:3C:F6:48:7D:88:96:5C:46:56:65:62:AF:E0:EE:4D:37:8D`.

### The phone does not find my computer.
Look that both are on the same Wi-Fi and that EviCam is open on the computer. On a new network, check that Windows
Firewall does not block EviCam. **Help** on the phone checks this for you.

### How do I remove it?
On Windows: Settings, Apps, Installed apps, EviCam, Uninstall. On the phone, remove the app as usual.
Your recordings stay.

## Help

Write to **contact@dnshstudio.com**, or open an issue here. Please do not send pictures of people, pairing codes or
passwords. To report a security problem, see [SECURITY.md](SECURITY.md).

---

<p align="center">
  <b>The lens you live with.</b><br>
  Made by DNSH Studio in Maharashtra, India.<br>
  © 2026 DNSH Studio. All rights reserved.
</p>

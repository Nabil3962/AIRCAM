# AirCam

**Your Phone. Your Webcam. No Cables.**

AirCam is a local-network smartphone webcam MVP. An iPhone or Android browser sends its camera to a Windows laptop over WebRTC. The laptop dashboard previews the stream, and OBS Studio can expose it as a selectable virtual camera for desktop meeting apps.

> Status: initial MVP source code. The end-to-end flow has not yet been tested on physical iOS, Android, Windows, OBS, Meet, Zoom, or Teams devices. Do not treat it as production-ready.

## What is implemented

- Node.js HTTPS server and WebSocket signaling
- Temporary QR pairing sessions with random tokens (10-minute expiry)
- Mobile camera page using `getUserMedia`
- Front/rear camera selection and 720p/1080p preference
- WebRTC video from phone to laptop (no cloud video relay)
- Laptop dashboard receiver
- Dedicated OBS Browser Source receiver page
- Basic connection/error states

## Requirements

- Windows 10/11 (or another Node.js-capable development computer)
- Node.js 20 or newer
- npm
- mkcert
- iPhone Safari or Android Chrome
- OBS Studio for virtual-camera integration
- Phone and laptop on the same trusted Wi-Fi/LAN

## 1. Install dependencies

Open PowerShell in the AirCam folder:

```powershell
npm install
```

## 2. Create a locally trusted HTTPS certificate

Camera access from a phone browser requires a secure context. `localhost` is treated specially on the computer itself, but a phone opening the laptop's LAN IP needs HTTPS and must trust the certificate authority.

Install mkcert using its official instructions: https://github.com/FiloSottile/mkcert

Then, in PowerShell from the AirCam project folder:

```powershell
mkdir certs
mkcert -install
```

Find your laptop's Wi-Fi IPv4 address:

```powershell
ipconfig
```

Use the IPv4 address shown under the active Wi-Fi adapter. Replace `192.168.1.25` below with that address:

```powershell
mkcert -key-file certs/key.pem -cert-file certs/cert.pem localhost 127.0.0.1 192.168.1.25
```

The generated certificate and key are local development secrets. Do not commit the `certs` folder; it is excluded by `.gitignore`.

### Trust the mkcert root CA on the phone

A certificate signed by your laptop's mkcert CA will not automatically be trusted by your phone.

On the laptop, locate the root CA directory:

```powershell
mkcert -CAROOT
```

Transfer `rootCA.pem` to your own phone using a trusted private method. Do not share `rootCA-key.pem` (the private CA key) with anyone or install it on a phone.

- **iPhone:** install the root certificate profile, then open Settings → General → About → Certificate Trust Settings and enable full trust for the mkcert root certificate.
- **Android:** install the CA certificate through the device's Security / Encryption & credentials settings. Exact menu wording varies by Android version. Some Android/browser configurations do not trust user-installed CAs for every use case; test on the target device.

Only trust a root CA you created and control. Remove it from your phone when you no longer need this development environment.

## 3. Start AirCam

```powershell
npm start
```

The terminal prints local network URLs. Open the URL using the laptop's Wi-Fi IPv4 address, for example:

```text
https://192.168.1.25:8443
```

Use the same address/interface that was included in the certificate. Keep the terminal open. Allow Node.js through Windows Firewall on **Private networks only** when Windows asks. Do not create a public-network or router port-forwarding rule.

If your computer has multiple network adapters (VPN, virtual machines, Ethernet and Wi-Fi), the first detected IPv4 address may not be the desired one. Check the printed address and use the correct active LAN interface. This MVP currently selects the first detected non-loopback IPv4 address automatically.

## 4. Connect a phone

1. Connect the laptop and phone to the same Wi-Fi network.
2. Open AirCam on the laptop.
3. Click **Generate QR code**.
4. Scan the QR code with the iPhone Camera app or Android camera/QR scanner.
5. Open the link in Safari (iPhone) or Chrome (Android).
6. Tap **Start camera** and grant camera permission.
7. Keep the mobile page open while streaming.

If the phone reports a certificate warning, stop and fix certificate trust. Do not bypass an unknown certificate warning.

## 5. Use the feed in OBS

1. Install and open OBS Studio.
2. In Sources, click **+ → Browser**.
3. Name the source `AirCam Receiver`.
4. Copy the OBS Receiver URL from the AirCam dashboard and paste it into the Browser Source URL field.
5. Set width to `1920` and height to `1080` (or use `1280 × 720` for a lighter stream).
6. Click OK. The OBS Browser Source joins the same AirCam session and receives its own WebRTC stream.
7. In OBS, click **Start Virtual Camera**.
8. In Google Meet, Zoom, or Teams, choose **OBS Virtual Camera** as the camera.

Keep the AirCam session active. The pairing token is included in the OBS URL, so treat that URL as private. Generate a new session if you shared it unintentionally.

## 6. Privacy and network notes

- The server is used for QR/session creation and WebSocket signaling.
- Video is sent directly over WebRTC between devices; this project does not upload or record video.
- The MVP configures no public STUN or TURN service. Same-LAN host-candidate connectivity is the intended path; browser, firewall, Wi-Fi client-isolation, VPN, or network policy can still prevent peers connecting.
- Guest Wi-Fi networks often isolate clients. Use a trusted private Wi-Fi network with client isolation disabled.
- The HTTPS server listens on `0.0.0.0` so other devices on the LAN can reach it. Windows Firewall should allow it only on Private networks. Do not expose it to the public internet.
- Pairing tokens expire after 10 minutes. This is a prototype security boundary, not a complete production authentication system.

## Troubleshooting

**QR link does not open**
- Confirm both devices are on the same Wi-Fi.
- Check that Windows Firewall allows Node.js on Private networks.
- Verify the laptop IP address has not changed; regenerate the certificate if needed.
- Do not use a VPN or guest Wi-Fi with client isolation.

**Camera permission is unavailable**
- Open the exact HTTPS link in Safari/Chrome.
- Trust the local mkcert CA on the phone.
- Grant camera permission in browser settings.
- Close other apps using the camera.

**Phone connects but video does not appear**
- Keep the mobile browser page open and screen awake.
- Check that the Wi-Fi router permits device-to-device traffic.
- Check Windows Firewall and VPN settings.
- Refresh the phone page and generate a new pairing session.

**OBS is black**
- Confirm the OBS Browser Source URL includes the current session and token.
- Make sure the phone has started its camera.
- Recreate the Browser Source after generating a new QR session.
- Ensure OBS can trust the same local certificate authority.

**1080p is unstable**
- Switch to 720p.
- Move both devices closer to the Wi-Fi access point.
- Close bandwidth-heavy apps.

## Development notes and known limitations

- The laptop dashboard and OBS Browser Source each establish a separate WebRTC receiver connection to the phone.
- Audio is intentionally not captured or transmitted.
- The browser may pause camera or network activity when the phone locks or the tab is backgrounded. Keep the screen awake for reliable meetings.
- Automatic ICE restart/reconnection is not fully implemented yet; refresh/re-pair may be required after a network change.
- The dashboard does not yet report true negotiated FPS/bitrate statistics.
- The app currently chooses the first detected LAN IPv4 address; multi-adapter selection should be added.
- Native Windows virtual-camera integration is not included. OBS Virtual Camera is the MVP bridge. A future native implementation needs a Windows Media Foundation virtual camera component and installer.
- Physical-device compatibility and latency need to be tested on target phones, Windows versions, browsers, OBS and meeting clients before release.

## Project structure

```text
AirCam/
├── client/
│   ├── css/       # Desktop and mobile styles
│   ├── js/        # Dashboard, camera, WebRTC receiver logic
│   ├── index.html
│   ├── mobile.html
│   └── obs.html
├── server/
│   └── server.js  # HTTPS, QR pairing, WebSocket signaling
├── certs/         # Local TLS files (not committed)
├── package.json
└── README.md
```

## License

MIT. Add a `LICENSE` file before publishing if you intend to distribute this project under the MIT License.

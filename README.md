# WiFi Speed Controller (prototype)

Two Android apps:
- **Admin**: starts a LAN HTTP control server on TCP port 8765.
- **Client**: registers with the Admin phone and reads its assigned download/upload limits.

## Important status
This is **Phase 1 only**. It proves LAN communication and per-device configuration storage. It does **not** yet limit network traffic. Do not treat the displayed Mbps values as enforced limits.

The Admin phone and Client phone must be on the same reachable LAN. On the Admin phone, start the server and find its Wi-Fi IPv4 address. Enter that address in the Client app.

## Build APKs with GitHub Actions
1. Upload all repository files while preserving folders.
2. Open **Actions**.
3. Select **Build Android APKs** and choose **Run workflow**.
4. Download the `WiFi-Speed-Controller-APKs` artifact from the completed run.

Debug APKs are for testing, not Play Store release. The prototype uses cleartext HTTP on the local network and should only be used on a trusted home network.

## Next phase
Implement robust pairing/authentication, periodic sync, persistence, and a tested Android VPN traffic-shaping engine with Wi-Fi-only routing. Android's VpnService requires user consent and has platform limitations.

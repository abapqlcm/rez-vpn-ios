# REZ VPN for iOS

SwiftUI + Metal port of the REZ VPN Android app. Connects over IKEv2 with the system VPN (NEVPNManager).

## Build

```bash
brew install xcodegen
xcodegen generate
open RezVPN.xcodeproj
```

CI (`.github/workflows/ios.yml`) builds on every push to `main`, captures simulator screenshots, and publishes an unsigned IPA to Releases.

## Install

See the latest release. The IPA is unsigned: use TrollStore, or sign it with your own Apple Developer account (the Personal VPN entitlement needs a paid account).

Android app: https://github.com/abapqlcm/rez-vpn-android

## Credits

REZ VPN started as a fork of the [strongSwan](https://www.strongswan.org) Android client (GPLv2 or later). The iOS port uses Apple's built-in IKEv2 client and ships no strongSwan code. Earth imagery: NASA Blue Marble. Font: Inter Tight (SIL OFL 1.1).

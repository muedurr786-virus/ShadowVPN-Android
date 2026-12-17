# ShadowVPN Android

A starter Android VPN client using the official embeddable WireGuard tunnel library.

## Build
1. Install Android Studio and JDK 17.
2. Open this folder in Android Studio.
3. Install Android SDK Platform 35 when prompted.
4. Let Gradle sync and download dependencies.
5. Connect an Android device (USB debugging enabled) or start an emulator.
6. Press Run. To make an APK, choose Build > Build Bundle(s) / APK(s) > Build APK(s).

## Connect
1. Get a valid WireGuard `.conf` profile from your VPN provider or your own WireGuard server.
2. Open ShadowVPN and select `SELECT VPN CONFIG (.conf)`.
3. Tap CONNECT and approve Android's VPN permission.
4. Tap DISCONNECT to stop the tunnel.

## Important: server access
The app and WireGuard library are free/open-source, but this ZIP does NOT include VPN servers,
server credentials, free server access, or a subscription. A working connection requires a
reachable WireGuard server and valid keys. You can host your own server or use a provider that
supplies a WireGuard profile. Free server hosting is subject to provider limits and terms.
Do not use random public configs: the server operator may observe traffic metadata and
unencrypted traffic.

## Limitations
Starter client only: no built-in server directory, automatic free-server discovery, kill-switch
settings, split tunneling UI, analytics, or account system. Not security-audited. For production,
add a reviewed server provisioning system, key lifecycle, leak protection tests, and security
review. ShadowVPN is independent and is not affiliated with Turbo VPN or WireGuard.

## References
- WireGuard embedding: https://www.wireguard.com/embedding/
- Android project: https://github.com/WireGuard/wireguard-android
- Maven artifact: https://central.sonatype.com/artifact/com.wireguard.android/tunnel

##S hadowVPN-Android/
├── settings.gradle.kts
├── build.gradle.kts
├── gradle.properties
├── README.md
├── PROJECT_STRUCTURE.txt
└── app/
    ├── build.gradle.kts
    └── src/main/
        ├── AndroidManifest.xml
        └── java/com/shadowvpn/app/
            └── MainActivity.kt

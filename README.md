# BLURTECH

White-label VPN client platform for independent VPN providers, and the free Blur Self-Host stack for people who want their own server.

## For VPN providers: BLURTECH

- Your clients, your brand, your servers.
- Native apps on 7 platforms: Android, iOS/iPadOS, macOS, Windows, Linux, Android TV and a browser extension, plus a future Apple TV app.
- Zero panel migration: opens existing subscription links from Remnawave, Marzban, 3x-ui and Hiddify. Existing Happ, v2RayTun and Hiddify clients keep working during the transition, and you can exit back to Happ in about a minute.
- Three unmodified open engines: AmneziaWG, Xray/Reality and Hysteria2, with an automatic fallback ladder, Kill Switch, per-app and per-site split routing.
- Rust/Go core, Ed25519 signatures, a live operator × location × protocol health map and in-app diagnostics.
- Pricing: $0/month platform fee, $100 operating deposit, first 100 active devices in Month 1 free, then $0.15 / $0.12 / $0.10 per active device per month by volume tier.
- Foreign-registered providers only, KYC at onboarding.
- Learn more: https://blurserver.com/providers.html

## Blur Self-Host: free 4-in-1 stack

One clean Debian or Ubuntu KVM VPS, about 10 minutes, zero terminal commands:

- Private VPN with AmneziaWG 3.1, Xray Reality and Hysteria2
- Nextcloud for photos and files
- Nextcloud Talk for chats and calls
- Vaultwarden password vault

Updates with backup and rollback, clean uninstall, zero vendor lock-in. With telemetry off, 0 bytes go to Blur domains.
- https://blurserver.com/selfhost.html

## Open-source boundary

- The client app binary is closed-source: this prevents clone apps and protects anti-DPI work.
- Open-source: `blur.sh` / `blur-node` server installer on GitHub, and the three upstream VPN engines (AmneziaWG, Xray-core, Hysteria2).
- The three engines ship unmodified; upstream engine updates reach the apps within 14 days of release.

## Links

- Website: https://blurserver.com/
- Download: https://blurserver.com/download.html
- VPS partner directory: https://blurserver.com/vps/
- Provider pilots: sales@blurserver.com

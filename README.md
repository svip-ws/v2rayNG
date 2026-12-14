# WS-VPN

Cross-platform desktop and Android network proxy console.
跨平台桌面与安卓网络代理控制台。

## Downloads / 下载

| Platform | Package | Size | Download |
| -------- | ------- | ---- | -------- |
| Windows x64 (portable) | `WS-VPN-windows-x64.zip` | 165 MB | [Download](https://github.com/svip-ws/v2rayNG/releases/latest/download/WS-VPN-windows-x64.zip) |
| Android (universal) | `WS-VPN_2.3.15_universal.apk` | 70 MB | [Download](https://github.com/svip-ws/v2rayNG/releases/latest/download/WS-VPN_2.3.15_universal.apk) |
| Checksums | `SHA256SUMS.txt` | 1 KB | [Download](https://github.com/svip-ws/v2rayNG/releases/latest/download/SHA256SUMS.txt) |

### Windows

1. Download and extract `WS-VPN-windows-x64.zip`.
2. Run `WS-VPN.exe`. Administrator privileges are recommended for system proxy and TUN modes.
3. The package is self-contained — no .NET runtime installation required. Xray / sing-box cores and rule databases are bundled in `bin/`.

### Android

- Universal APK: supports `arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`.
- Minimum Android 7.0 (API 24).
- This build uses its own signing key, so uninstall the official v2rayNG app before installing if it is present.
- Android client is a customized build of [v2rayNG](https://github.com/2dust/v2rayNG) (GPL-3.0); corresponding source is available at the upstream link.

## Platforms / 支持平台

| Platform | x64 | x86 | arm64 |
| -------- | --- | --- | ----- |
| Windows  | ✅  | ✅  | ✅    |
| Linux    | ✅  | -   | ✅    |
| macOS    | ✅  | -   | ✅    |
| Android  | ✅  | ✅  | ✅    |

## Tech Stack / 技术栈

- .NET 10
- Avalonia UI
- C#

## Build / 构建

Prerequisites: .NET 10 SDK.

```bash
dotnet build v2rayN/v2rayN/v2rayN.Desktop/v2rayN.Desktop.csproj -c Release
```

## License / 许可证

GPL-3.0. See [LICENSE](LICENSE).

# Hokio releases

Official [Hokio](https://hokio.dev) release packages and installers.

## Linux

Install Hokio for your user with curl and sha256sum. You can [review the installer](install.sh) first.

```sh
curl -fsSL https://hokio.dev/download/install.sh | sh
```

The installer checks the downloaded binary against the release checksum and verifies its version. It installs to `$HOME/.local/bin/hokio` without starting a service or changing your device credentials.

For a new device, run `"$HOME/.local/bin/hokio" setup`, then `"$HOME/.local/bin/hokio" run`. For an existing setup, use `"$HOME/.local/bin/hokio" status` to check the connection.

- [Current release and checksums](https://github.com/HokioDev/hokio-releases/releases/latest)
- [Installation guide, Microsoft Store and APT](https://hokio.dev/downloads)
- [Legacy Webhook connector installer](install-legacy.sh) for existing `hokio-agent` installations

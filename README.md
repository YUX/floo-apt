# Floo APT Repository

Official APT repository for Floo - High-performance tunneling in Zig.

## Installation

```bash
# Add repository (once GitHub Pages is enabled)
curl -fsSL https://yux.github.io/floo-apt/pubkey.gpg | sudo gpg --dearmor -o /usr/share/keyrings/floo.gpg
echo 'deb [signed-by=/usr/share/keyrings/floo.gpg] https://yux.github.io/floo-apt stable main' | sudo tee /etc/apt/sources.list.d/floo.list

# Install
sudo apt update
sudo apt install floo
```

## Status

⏳ Repository is being set up. Packages will be available shortly.

## Documentation

See [main repository](https://github.com/YUX/floo) for complete documentation.

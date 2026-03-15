# Installation Guide

This guide will help you install PixelCraft on your system.

## Windows

1. Download the latest release from [Releases](https://github.com/Huangjp0915/PixelCraft/releases)
2. Run the installer (`.msi` or `.exe`)
3. Follow the installation wizard
4. Launch PixelCraft from the Start menu

## macOS

1. Download the latest `.dmg` file from [Releases](https://github.com/Huangjp0915/PixelCraft/releases)
2. Open the DMG file
3. Drag PixelCraft to the Applications folder
4. Launch from Applications (you may need to allow it in System Preferences > Security & Privacy)

## Linux

### AppImage

```bash
# Download the AppImage file
chmod +x PixelCraft-*.AppImage
./PixelCraft-*.AppImage
```

### DEB Package (Ubuntu/Debian)

```bash
sudo dpkg -i pixelcraft_*.deb
sudo apt-get install -f  # Install dependencies if needed
```

### RPM Package (Fedora/RHEL)

```bash
sudo rpm -i pixelcraft-*.rpm
```

## System Requirements

### Minimum Requirements

- **Windows**: Windows 10 or later
- **macOS**: macOS 10.13 or later
- **Linux**: Modern Linux distribution with GTK 3.0+

### Recommended

- 4 GB RAM
- 500 MB free disk space
- Modern CPU (multi-core recommended for better performance)

## Troubleshooting

### Windows

- If the installer fails, try running as administrator
- Ensure you have sufficient disk space
- Check Windows Defender or antivirus software isn't blocking the installation

### macOS

- If you see "PixelCraft cannot be opened because it is from an unidentified developer":
  1. Go to System Preferences > Security & Privacy
  2. Click "Open Anyway" next to the message about PixelCraft
- For Gatekeeper issues, you may need to allow the app in Security & Privacy settings

### Linux

- If you encounter missing dependencies, install them using your package manager:
  ```bash
  # Ubuntu/Debian
  sudo apt-get install libwebkit2gtk-4.0-dev libgtk-3-dev
  
  # Fedora/RHEL
  sudo dnf install webkit2gtk3 gtk3-devel
  ```

## Next Steps

After installation, check out the [Getting Started](Getting-Started) guide to learn how to use PixelCraft.

---

[← Back to Home](Home) | [Next: Getting Started →](Getting-Started)

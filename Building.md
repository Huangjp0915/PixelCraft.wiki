# Building Guide

This guide explains how to build PixelCraft from source for different platforms.

## Prerequisites

Make sure you have completed the [Development Guide](Development) setup before building.

## Build for All Platforms

```bash
npm run tauri build
```

This will build for your current platform.

## Build for Specific Platform

### Windows

```bash
npm run tauri build -- --target x86_64-pc-windows-msvc
```

**Output locations:**
- MSI installer: `src-tauri/target/release/bundle/msi/`
- NSIS installer: `src-tauri/target/release/bundle/nsis/`

### macOS

#### Intel (x86_64)

```bash
npm run tauri build -- --target x86_64-apple-darwin
```

#### Apple Silicon (ARM64)

```bash
npm run tauri build -- --target aarch64-apple-darwin
```

**Output location:**
- DMG: `src-tauri/target/release/bundle/macos/`

### Linux

```bash
npm run tauri build -- --target x86_64-unknown-linux-gnu
```

**Output locations:**
- AppImage: `src-tauri/target/release/bundle/appimage/`
- DEB package: `src-tauri/target/release/bundle/deb/`

## Build Configuration

The build configuration is located in `src-tauri/tauri.conf.json`. Key settings:

- **Version**: Update in `package.json`, `Cargo.toml`, and `tauri.conf.json`
- **Icons**: Located in `src-tauri/icons/`
- **Bundle settings**: Configured in `tauri.conf.json` under `bundle`

## Code Signing (Optional)

### Windows

For code signing on Windows:
1. Obtain a code signing certificate
2. Configure `bundle.windows.certificateThumbprint` in `tauri.conf.json`

### macOS

For code signing on macOS:
1. Obtain an Apple Developer certificate
2. Configure `bundle.macOS.signingIdentity` in `tauri.conf.json`
3. Set up entitlements if needed

## Troubleshooting

### Build Fails

- Ensure all dependencies are installed
- Check Rust version: `rustc --version` (should be 1.70+)
- Verify Node.js version: `node --version` (should be 18+)
- Clear build cache: `cargo clean` in `src-tauri/` directory

### Missing Dependencies

- **Windows**: Install Visual C++ Build Tools
- **macOS**: Install Xcode Command Line Tools
- **Linux**: Install all required system libraries (see Development Guide)

### Large Bundle Size

- Ensure you're building in release mode (default for `tauri build`)
- Check for unnecessary dependencies
- Optimize images and assets

## Performance Tips

1. Use `--release` flag (automatically used by `tauri build`)
2. Ensure frontend is built with production optimizations
3. Check `tauri.conf.json` for optimization settings

## Version Management

When releasing a new version, update:

1. `package.json` - `version` field
2. `src-tauri/Cargo.toml` - `version` field
3. `src-tauri/tauri.conf.json` - `version` field

All three must match!

## Continuous Integration

For CI/CD pipelines:

```bash
# Install dependencies
npm install

# Build
npm run tauri build
```

Example GitHub Actions workflow can be set up to build for multiple platforms automatically.

---

[← Back to Home](Home) | [Next: Contributing →](Contributing)

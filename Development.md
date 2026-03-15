# Development Guide

This guide will help you set up a development environment for PixelCraft.

## Prerequisites

- **Node.js** 18+ and npm
- **Rust** 1.70+ ([rustup](https://rustup.rs/))
- **Tauri CLI**: `npm install -g @tauri-apps/cli@latest`

## Platform-Specific Requirements

### Windows

- Microsoft Visual C++ Build Tools or Visual Studio 2019+
- Windows SDK

### macOS

- Xcode Command Line Tools: `xcode-select --install`
- macOS 10.13+

### Linux (Ubuntu/Debian)

```bash
sudo apt update
sudo apt install libwebkit2gtk-4.0-dev \
    build-essential \
    curl \
    wget \
    libssl-dev \
    libgtk-3-dev \
    libayatana-appindicator3-dev \
    librsvg2-dev
```

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/Huangjp0915/PixelCraft.git
cd PixelCraft
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Run in Development Mode

```bash
npm run tauri dev
```

This will:
- Start the Vite dev server for the frontend
- Compile and run the Rust backend
- Open the application window
- Enable hot-reload for frontend changes

### 4. Build for Production

```bash
npm run tauri build
```

## Development Scripts

```bash
# Development
npm run dev          # Start Vite dev server (frontend only)
npm run tauri dev    # Start Tauri dev mode (full app)

# Building
npm run build        # Build frontend only
npm run tauri build  # Build complete application

# Code Quality
npm run lint         # Run ESLint
npm run format       # Format code with Prettier
```

## Project Structure

```
PixelCraft/
├── src/                    # Frontend source code
│   ├── app/               # Main app component
│   ├── components/        # React components
│   │   ├── about/         # About dialog
│   │   ├── common/        # Common UI components
│   │   ├── editor/        # Editor components
│   │   ├── export/        # Export dialog
│   │   ├── help/          # Help dialog
│   │   ├── import/        # Import components
│   │   ├── layout/        # Layout components
│   │   ├── palette/       # Palette editor
│   │   └── transform/     # Transform controls
│   ├── hooks/             # React hooks
│   ├── locales/           # Internationalization
│   ├── services/          # Service layer
│   ├── store/             # Zustand stores
│   ├── styles/            # Global styles
│   ├── types/             # TypeScript types
│   └── utils/             # Utility functions
├── src-tauri/             # Rust backend
│   ├── src/
│   │   ├── commands/      # Tauri commands
│   │   ├── errors/        # Error types
│   │   ├── image_core/    # Image processing
│   │   ├── models/        # Data models
│   │   └── main.rs        # Entry point
│   ├── icons/             # Application icons
│   ├── capabilities/      # Tauri capabilities
│   └── tauri.conf.json    # Tauri configuration
├── docs/                  # Documentation
├── scripts/               # Build scripts
└── package.json           # Node.js dependencies
```

## Technology Stack

### Frontend

- **React 18.3** - UI framework
- **TypeScript 5.5** - Type safety
- **Vite 5.4** - Build tool and dev server
- **Konva 10.0** - 2D canvas library
- **React Konva 18.2** - React bindings for Konva
- **Zustand 5.0** - State management
- **React Router 6.26** - Routing (if needed)

### Backend

- **Rust 1.70+** - System programming
- **Tauri 2.1** - Desktop framework
- **image 0.25** - Image processing
- **color_quant 1.1** - Color quantization (NeuQuant)
- **serde 1.0** - Serialization

### Development Tools

- **ESLint** - Linting
- **Prettier** - Code formatting
- **TypeScript** - Type checking

## Code Style

- Follow existing code style and patterns
- Use TypeScript for type safety
- Write meaningful commit messages
- Add comments for complex logic
- Keep functions focused and small

## Debugging

### Frontend

- Use browser DevTools (available in dev mode)
- React DevTools extension recommended
- Check console for errors and warnings

### Backend

- Rust compiler provides excellent error messages
- Use `println!` or `dbg!` macros for debugging
- Check Tauri logs in the console

## Testing

Currently, manual testing is used. Automated tests may be added in the future.

## Contributing

See the [Contributing](Contributing) guide for information on how to contribute to the project.

---

[← Back to Home](Home) | [Next: Building →](Building)

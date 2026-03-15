# Getting Started

Welcome to PixelCraft! This guide will help you get started with converting images to pixel art and editing them.

## Basic Workflow

### 1. Import an Image

- Click the **"Import Image"** button in the welcome screen
- Or **drag and drop** an image file directly into the window
- Supported formats: **JPG**, **PNG**

### 2. Adjust Parameters

In the right sidebar, you can adjust various parameters:

- **Resolution**: Set the target pixel art dimensions (width × height)
- **Pixel Size**: Control how large each pixel appears on the canvas
- **Palette Count**: Choose the number of colors (2-256)
- **Dithering**: Enable/disable error diffusion dithering (Floyd-Steinberg algorithm)
- **Background**: Choose transparent or solid color background

### 3. Generate Pixel Art

- Click the **"Generate Pixel Art"** button
- Wait for processing to complete (progress will be shown)
- The pixel art will appear in the editor canvas

### 4. Edit Your Art

Use tools from the left toolbar:

- **B** - Brush tool: Paint pixels with the selected color
- **E** - Eraser tool: Remove pixels
- **I** - Eyedropper tool: Pick colors from the canvas
- **P** - Paint bucket tool: Fill areas with flood fill
- **S** - Selection tool: Select and manipulate pixel regions

**Tips:**
- Select colors from the palette on the right
- Use mouse wheel or zoom controls to zoom in/out
- Hold **Space** and drag to pan the canvas
- Press **G** to toggle the pixel grid

### 5. Save Your Work

- **Save Project** (`Ctrl+S`): Save as `.pixproj` file (includes all settings and pixel data)
- **Save As** (`Ctrl+Shift+S`): Save to a new location
- **Export** (`Ctrl+E`): Export as PNG or JPG image file

## Advanced Features

### Project Files

PixelCraft saves your work as `.pixproj` files, which include:
- Source image path
- Transform settings (resolution, palette count, etc.)
- Complete pixel document data
- Canvas size and settings

**To open a project:**
- Double-click a `.pixproj` file (if file association is set up)
- Use **File > Open Project** (`Ctrl+O`)
- Drag and drop a `.pixproj` file into the window

### Customizable Shortcuts

- Press **F1** to open the help dialog and view all available shortcuts
- Shortcuts can be customized in Settings (coming soon)

### Theme Switching

- Toggle between dark and light themes from the menu
- Theme preference is saved automatically
- The app can detect your system theme preference

### Mirror Drawing

Enable mirror drawing modes for symmetric pixel art:
- **Horizontal Mirror**: Draws on both left and right sides simultaneously
- **Vertical Mirror**: Draws on both top and bottom sides simultaneously
- **Both**: Creates 4-way symmetry

### Export Options

When exporting:
- Choose between **PNG** (with transparency support) or **JPG** (with quality control)
- Set custom export dimensions (can be different from canvas size)
- Preview the export before saving

## Tips and Tricks

1. **Start with lower resolutions** (e.g., 32x32 or 64x64) for faster processing
2. **Use fewer colors** (8-16) for a more classic pixel art look
3. **Enable dithering** for smoother color transitions
4. **Use the grid** (`G` key) to see individual pixels clearly
5. **Zoom in** when working on fine details
6. **Save frequently** to avoid losing your work

## Keyboard Shortcuts

For a complete list of keyboard shortcuts, see the [Keyboard Shortcuts](Keyboard-Shortcuts) page.

## Next Steps

- Learn about all available [Keyboard Shortcuts](Keyboard-Shortcuts)
- Check out the [Development Guide](Development) if you want to contribute
- Report issues or request features on [GitHub Issues](https://github.com/Huangjp0915/PixelCraft/issues)

---

[← Back to Home](Home) | [Next: Keyboard Shortcuts →](Keyboard-Shortcuts)

## 1. What is PixelCraft?

PixelCraft is a desktop pixel art conversion and editing tool, primarily used for:

- Converting ordinary images to pixel art

- Performing pixel-level editing on the generated result

- Saving the project and exporting the finished product

---
## 2. Which image formats does PixelCraft support?

Currently, it primarily supports:

- JPG

- PNG

---
## 3. What is `.pixproj`?

`.pixproj` is PixelCraft's project file format, used to save:

- Project settings

- Pixel data

- Color palette

- Related metadata

Its purpose is to facilitate continued editing later, rather than requiring you to re-import the image.

---
## 4. What are the differences between exporting PNG and JPG?

### PNG

- Lossless

- Supports transparent backgrounds

- Better for saving pixel art finished products

### JPG

- Lossy compression

- Files are usually smaller

- Does not support transparent backgrounds

---

## 5. Why does the imported image look so different from the original?

This is a normal result of pixelation, mainly affected by the following factors:

- Low resolution

- Insufficient color count

- Different dithering settings

- Too much detail in the original image

We suggest trying:

- Increase logical resolution

Increase the number of colors

Adjust dithering options

---

## 6. Why save the entire project instead of just exporting PNG?

Because exporting PNG only yields the final image, while saving the entire project preserves:

- Editing state

- Color palette

- Image parameters

- Data that can still be modified

---

## 7. Is PixelCraft cross-platform?

The project aims to support:

- Windows
- macOS
- Linux

Please refer to the Release page for specific available platforms.

---

## 8. Is the project open source?

Yes. You can view the source code, submit issues, or contribute on GitHub.

---

## 9. Can I directly double-click `.pixproj` to open it?

This is one of the desktop integration features the project is expected to support. Please check the corresponding version notes to see if this is already implemented in the current version.

---

## 10. Why did my build fail?

Please check the following first:

- Node.js version

- Rust version

- Tauri CLI installation

- Platform build dependencies complete

For detailed instructions, please refer to:

- [[Installation-and-Setup]]

- [[Development-Guide]]
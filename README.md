# Lumen

*Light to create.*

Lumen is a free, open raster image editor for photography and drawing — built as an honest alternative for people tired of expensive subscriptions and predatory pricing from big creative software.

Made for artists, photographers, and anyone who just wants to create without being held hostage by a paywall.

## Status

**Work in progress.** Currently around 4 of 7 MVP phases complete.

### What works today
- Multi-layer raster editing with masks
- Brush and eraser engine with pressure sensitivity
- Selections (rectangle, lasso) with marching ants
- Free Transform, Move, Bucket fill, Eyedropper
- Non-destructive adjustment layers (Brightness/Contrast, Levels, Curves, Hue/Saturation)
- Full undo/redo via command pattern
- Light and dark themes
- Workspaces (Photo / Drawing)

### Roadmap
- History panel with click-to-jump
- Native `.lumen` file format
- PSD import (via ag-psd)
- PNG/JPG export
- Autosave and crash recovery
- Command palette

## Built with

- Electron + TypeScript (strict)
- WebGL2 (hand-written shaders, no graphics libs)
- Custom UI (no React/Vue/Tailwind/Bootstrap)
- Bootstrap Icons (assets only, MIT)
- fflate (the only runtime dep besides Electron)

## License

TBD

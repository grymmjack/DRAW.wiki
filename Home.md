<div align="center">

<img src="https://raw.githubusercontent.com/grymmjack/DRAW/main/docs/MANUAL/images/DRAW-logo-hd.png" alt="DRAW logo" width="512" />

# DRAW — User Manual

### An art editor written in QB64-PE — that exports your artwork as QB64 source code.

**Version 3.0.0** · Manual revision 2026-12-14

By Rick Christy ([grymmjack](https://github.com/grymmjack)) · [github.com/grymmjack/DRAW](https://github.com/grymmjack/DRAW) · MIT License

---

<img src="https://raw.githubusercontent.com/grymmjack/DRAW/main/ASSETS/ICONS/icon-1024.png" alt="DRAW icon" width="256" />

---

###### Inspired by Dazzle Draw, Deluxe Paint, Grafx2, Inkscape, The GIMP, and yes... Photoshop

</div>



<div class="page-break"></div>

<div class="toc">

## Table of Contents

1. **[Ch. 01  🎬 Introduction & Setup](01%20-%20Introduction)**  
    What DRAW is, how to install it, and a 5-minute UI tour.
2. **[Ch. 02  🖌️ Core Drawing Fundamentals](02%20-%20Drawing%20Fundamentals)**  
    Brush, dot, lines, shapes, polygons, fills, spray and eraser.
3. **[Ch. 03  🎨 Color & Palette Mastery](03%20-%20Color%20Palette)**  
    FG/BG, color picker, mixer, 56 built-in palettes, the Swatches panel, palette ops, color cycling.
4. **[Ch. 04  📚 Layer System Deep Dive](04%20-%20Layers)**  
    64 layers, opacity, 19 blend modes, groups, symbols.
5. **[Ch. 05  ✂️ Selection & Clipboard](05%20-%20Selection%20Clipboard)**  
    Marquee, freehand, wand, copy/cut/paste, stroke selection.
6. **[Ch. 06  🔄 Transforms & Image Adjustments](06%20-%20Transforms%20Adjustments)**  
    Flip, rotate, scale, transform overlay, color correction.
7. **[Ch. 07  📝 Text System](07%20-%20Text)**  
    Fonts, rich text, text layers, character mode.
8. **[Ch. 08  📐 Grid, Symmetry & Drawing Aids](08%20-%20Grid%20Symmetry)**  
    4 grid geometries, 3 symmetry modes, angle snap, crosshair.
9. **[Ch. 09  🪄 Custom Brushes & Drawer Panel](09%20-%20Brushes%20Drawer)**  
    Capture, transform, recolor, 30-slot drawer, dithering.
10. **[Ch. 10  💾 File I/O & Export](10%20-%20File%20Io)**  
    Open/save, the `.draw` format, 9 export formats, color cycling formats (QB64, GIF, LBM), sprite extraction.
11. **[Ch. 11  🖥️ Canvas & View Controls](11%20-%20Canvas%20View)**  
    Zoom, pan, preview window, tile mode, reference image.
12. **[Ch. 12  ⚙️ UI Customization & Settings](12%20-%20Settings)**  
    Settings dialog, theming, panel docking.
13. **[Ch. 13  🔊 Audio — Music & Sound Effects](13%20-%20Audio)**  
    SFX bank, tracker music, customization.
14. **[Ch. 14  🔍 Pixel Art Analyzer](14%20-%20Analyzer)**  
    Find and fix orphans, jaggies, banding, pillow shading, doubles.
15. **[Ch. 15  🖼️ Reference Image & Import](15%20-%20Reference%20Import)**  
    Tracing, oversized image import, Aseprite/PSD support.
16. **[Ch. 16  ⌨️ Keyboard Shortcuts & Command Palette](16%20-%20Shortcuts)**  
    200+ commands at your fingertips.
17. **[Ch. 17  ↩️ Undo, Redo & History](17%20-%20History)**  
    The unified history system, text-local undo, fearless experimentation.
18. **[Ch. 18  🎓 Real-World Pixel Art Workflows](18%20-%20Workflows)**  
    Game sprites, tileable textures, isometric, mandalas, ANSI art.
19. **[Ch. 19  💡 Tips, Tricks & Advanced Techniques](19%20-%20Tips)**  
    10 time-savers, advanced layer techniques.
20. **[Ch. 20  📋 Appendix — Quick Reference](20%20-%20Appendix)**  
    Full cheat sheet, 56 palettes, 19 blend modes.

21. **[Ch. 21  🤖 AI Image Generation](21%20-%20Ai%20Generation)**  
    Optional and off by default. External generators, prompts, styles, batches.
22. **[Ch. 22  🧰 Workspaces & Screenshot Annotation](22%20-%20Workspaces%20Capture)**  
    Layout presets (panels, toolbox, menus, keys), the configurator, Capture Screen and the Annotate tools.
23. **[Ch. 23  🧩 Code Layers](23%20-%20Code%20Layers)**  
    Layers drawn by QB64-PE programs: writing one, directives, the values DRAW passes, refresh, saving, trust, Settings > CODE.

</div>

<div class="page-break"></div>

## About this Manual

This manual is the companion reference to the DRAW art editor. It mirrors the structure of the upcoming 55-episode video tutorial series and walks you from "I just installed DRAW" through real-world pixel-art workflows, advanced layer techniques, and the quirky touches that only DRAW offers — like exporting your artwork as runnable QB64 source code.

You can read it cover-to-cover, jump to any chapter from the [Table of Contents](#table-of-contents), or use it as a quick-reference once you know your way around. Every chapter ends with practical exercises and every keyboard shortcut you'll see in the manual is also listed in the [appendix](20%20-%20Appendix) and the live, registry-generated [`SHORTCUTS.md`](../SHORTCUTS) (keyboard **and** mouse).

### Who this is for

- 🎨 **Pixel artists** moving from DPaint / Aseprite / ProMotion who want a free open-source alternative.
- 🎮 **Game developers** who need fast sprite, tile, and palette workflows with deep export options.
- 💻 **QB64-PE / QBasic enthusiasts** who appreciate that the whole editor and its native export format is QB64 code.
- 🆕 **Newcomers to pixel art** who want a guided walkthrough rather than a feature dump.

### Conventions used in this manual

| Convention | Meaning |
| --- | --- |
| `Ctrl+S` | Press the keys together. On macOS, `Ctrl` is `⌘ Cmd` unless the manual says otherwise. |
| `B` | Press a single key (no modifier). |
| `[ ]` | Brackets around a key reference (often used for brush size keys). |
| **Click** / **Right-click** / **Middle-click** | Mouse buttons L / R / M. |
| **Drag** | Press and hold the left mouse button while moving. |
| 🎯 *Goal* | What you'll be able to do after the section. |
| 🎨 *Try it* | A short, practical exercise. |
| 💡 *Tip* | Something useful but optional. |
| ⚠️ *Gotcha* | Something that commonly trips people up. |

<div class="page-break"></div>

## How this manual is organized

```
docs/
├── MANUAL.md            ← this cover + master TOC
└── MANUAL/
    ├── 01-introduction.md       … 23-code-layers.md
    ├── SCREENSHOTS.md   ← capture checklist for missing visuals
    └── images/          ← captured screenshots + placeholder.svg
```

If you are reading this on GitHub, every chapter link above will jump straight to the rendered chapter file. If you are reading offline in VS Code, open the Markdown preview (`Ctrl+Shift+V`) on this file and the entire manual is one click away.

---

## Contributing & feedback

DRAW and this manual are open source. If you find a mistake, or want to add a workflow, please open an issue or pull request on the [GitHub repository](https://github.com/grymmjack/DRAW). Thank you for reading — now go make something pixelated.

— *grymmjack*

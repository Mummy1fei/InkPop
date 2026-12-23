# InkPop

[简体中文](README.md) · **English** · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Português do Brasil](README.pt-BR.md) · [Русский](README.ru.md)

[Changelog](CHANGELOG.md) · [Releases](https://github.com/Mummy1fei/InkPop/releases/latest) · [Source code](https://github.com/Mummy1fei/InkPop-source)

InkPop is a Windows painting and image editor built on PhotoCraft v0.5.0. It supports familiar Photoshop workflows for PSD editing, selections, layers and masks, adjustment layers, Free Transform, Smart Objects, and Smart Filters.

## Run on Windows

Get the clean Windows x64 portable ZIP from the [release page](https://github.com/Mummy1fei/InkPop/releases/latest). Extract the entire archive and run `InkPop.exe`. For pen pressure, add that executable to your tablet driver’s application settings, then start InkPop and test a brush stroke.

## PSD editing and compositing

Work with layers, masks, and Smart Objects in PSD files. Use Free Transform to reposition or resize selected content. An active selection can become an editable mask on a new adjustment layer, and Smart Filters can be copied between Smart Objects.

[![InkPop's editing workspace and Layers panel](media/inkpop-editing-workbench.png)](media/inkpop-editing-workbench.png)

*Editing workspace · Selections, layers, and masks*

## Painting and workspace

- **Brushes and mixing.** Import Photoshop ABR brushes and TPL painting tool presets with supported sampled tips, textures, dual brushes, spacing, and mixing settings. The Mixer Brush picks up and carries color and mixes it on the return stroke.
- **Natural strokes.** Press F5 for watercolor and oil brush modes with controls for wetness, paint load, mixing, and oil thickness. Save settings per brush, use sampled tips along the stroke path, and enable 3D bristles or wet-paint flow. PCraft files can store wet-paint state.
- **Workspace.** Move or dock the toolbar and panels, customize the right-side shortcuts, and save named layouts and custom palettes.

[![InkPop toolbar, canvas, and configurable panels](media/inkpop-workspace-docking.png)](media/inkpop-workspace-docking.png)

*Workspace · Toolbar and panel layout*

## Camera Raw color and lens effects

- **Film simulation.** Use 47 offline Fotufilm color and tone profiles, including Velvia 50 and Provia 100F. Browse photo thumbnails in six categories, search and favorite profiles, and adjust film strength, tone, color, fade, warmth, and highlight softening. Save settings as presets.
- **Lens blur.** Click the photo to set focus, adjust the focus range, blur amount, and bokeh highlight boost, and choose circular, hexagonal, or octagonal bokeh.
- **Optics and glow.** Adjust center distortion with fixed image edges, vignetting, and red/blue radial chromatic aberration. Combine film halation, lens bloom, and horizontal light streaks, with controls for glow radius and highlight threshold.

The film profiles are adapted from Fotufilm under CC BY-SA 4.0. See the [source, attribution, and adaptation notice](https://github.com/Mummy1fei/InkPop-source/blob/main/crates/algo/assets/fotufilm/NOTICE.txt).

[![InkPop Camera Raw Film Simulation panel](media/inkpop-film-library.png)](media/inkpop-film-library.png)

*Film Simulation · Profile thumbnails, favorites, and fine-tuning*

[![InkPop Camera Raw Optics panel with an effects preview](media/inkpop-camera-raw-optics.png)](media/inkpop-camera-raw-optics.png)

*Optics · Film halation, lens bloom, and horizontal light streaks*

## Source and licenses

Built on [PhotoCraft v0.5.0](https://github.com/storytold/photocraft/releases/tag/v0.5.0). [InkPop distribution terms](https://github.com/Mummy1fei/InkPop-source/blob/main/LICENSE-InkPop.md) · [Third-party attribution](https://github.com/Mummy1fei/InkPop-source/blob/main/ATTRIBUTION.md) · [Notices](https://github.com/Mummy1fei/InkPop-source/blob/main/NOTICE).

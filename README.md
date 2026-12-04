# Emulsion Lab

![Emulsion Lab](images/screenshot.png)

A one-time-purchase photo editor for Windows. No subscription, no account, no cloud: everything runs on your computer and your photos never leave it.

## Download

**Latest: [Emulsion Lab 4.5.1](https://github.com/EmulsionLab/Emulsion-Lab-Release/releases/tag/v4.5.1)**

- **Emulsion Lab_4.5.1_x64-setup.exe**: the Windows installer, about **380 MB** (the on-device AI models for denoise, masks, fill, upscale, Restore, Colorize and Enhance are included, so nothing is downloaded later).
- **Emulsion-User-Guide.pdf**: the user guide. It covers 4.5.0; everything in it still applies to 4.5.1.

Windows 10 or 11, 64-bit. The installer installs for your Windows user only (no administrator rights needed) and fetches Microsoft WebView2 if it is missing. Updates install over the old version and keep your license, Library and settings. A license key is needed to activate; after activation Emulsion Lab works offline.

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="images/denoise-compare.png" alt="AI denoise before and after"><br><sub><b>AI denoise</b>: clean shadows without losing detail</sub></td>
    <td width="50%"><img src="images/before-after.png" alt="Before and after comparison"><br><sub><b>Before / After</b>: compare any edit in place</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="images/library.png" alt="Library"><br><sub><b>Library</b>: rate, label and filter thousands of photos</sub></td>
    <td width="50%"><img src="images/subject-select.png" alt="AI subject selection"><br><sub><b>Subject selection</b>: one box, clean edges</sub></td>
  </tr>
  <tr>
    <td colspan="2"><img src="images/glow.png" alt="Glow adjustment"><br><sub><b>Glow</b>: halation, diffusion and bloom looks</sub></td>
  </tr>
</table>

## What's new in 4.5.1

- **Crop to print** (Restore panel): on a flatbed scan of a print, Restore finds the photo on the page, straightens it and puts the crop box on it, ready to apply.
- **Better colour on faded print scans**: Restore now fixes the pink-red cast of prints whose colours faded, uses faces in the photo to get skin tones right, and no longer leaves dark or light bands along the edges.
- **Restore leaves real colours alone**: the colour cast is judged only from things that should be white or grey, so a blue backdrop or a red dress is no longer "corrected". **Pick neutral** lets you tap something white or grey to set it yourself.
- Fixes for AI denoise, Colorize and Enhance after a crop or AI upscale.

Full notes: [CHANGELOG.md](CHANGELOG.md).

## License

See [License](License). Third-party components are covered by their own licenses, listed in the app's About screen.

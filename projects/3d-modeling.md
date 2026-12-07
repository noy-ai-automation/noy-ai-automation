# 🛠️ 3D Modeling: design, check and print parts, by talking

[← Back to profile](../README.md)

<p align="center"><img src="../assets/3d-modeling-logo.png" alt="3D Modeling logo" width="220"></p>

> 🔒 Source code is private.

**A Windows and Android app that takes a part from an idea to a finished print, made for people who have never used CAD.**

Describe the part in words or show a photo, and an AI assistant builds a real, editable 3D model. The app checks it, prepares it for the printer and sends it to the 3D printer at home, then follows the print and tells you when it's done.

## Design without CAD knowledge

- **Talk to it.** "A bracket 60 mm wide with two 5 mm holes" becomes a parametric solid: boxes, cylinders, extrusions, revolves, holes and rounded corners, every number editable afterwards.
- **Photo to part.** Circle the part in a photo and the app traces its outline. Calibrate with two points for real size.
- **Measure from a photo**, use the phone as an angle gauge, and keep your own vehicle's measurements so the assistant can use them.
- **Quick makers** for one-colour prints: lithophanes, light boxes, keychains from a logo, signs in Hebrew or English, pixel mosaics and vases, each with a live preview.
- **Statue from a photo.** Free, open-source image-to-3D models turn a photo into a closed, printable statue with a flat base and an engraved name, inside the app.
- **Anchors.** Lock any dimension and nothing (not you, not the AI) can move it by accident.
- **Versions** for every part, assemblies of several parts, and 2D drawings and DXF export for CNC cutting.

## From model to print

- **Import almost anything:** STL, 3MF, OBJ, GLB, ready G-code, images, PDF and DXF.
- **Ready for the printer:** finds the best orientation, turns the part to fit the bed, splits a part that is too big into pieces that fit, suggests a quick test print of the critical area, and estimates time and filament.
- **Slices on the PC** and sends the file to the printer over the home network: print now, or schedule it for later.
- **Live printer screen:** progress, temperatures, camera, pause / cancel / light, files on the printer, and print history with the printer's own picture of each print.
- **Notifications on the phone** when a print starts, is about to finish, finishes or stops with an error, even when the app is closed.
- **A print assistant** that suggests and applies slicer settings for the part, and explains a G-code file in plain language.

## Engineering highlights

- **One codebase, two platforms.** The whole app is an offline web app inside a thin Flutter shell (WebView2 on Windows, WebView on Android). Solids are built with a WebAssembly geometry kernel that always produces closed, printable meshes.
- **The phone uses the PC.** A paired, local connection lets the phone use the PC's slicer, printer link and AI assistant, from home or over a private VPN, and keeps the parts library in sync between the two, with safe handling of edits made on both.
- **AI with guard rails.** The assistant edits the model only through the same checked path as the user: anchors are respected, every change can be undone, and it asks before it guesses.
- **Tested headless.** Every screen and flow runs in automated browser tests at phone and desktop sizes, plus unit tests for the printer link, print history and sync.
- **Hebrew first,** full RTL, light and dark themes, built for touch and for the mouse.

## Status

In daily use on a Windows PC and an Android phone with a home 3D printer. Updates reach the phone through a private test channel. Next: more print-quality suggestions and real-print validation of the quick makers.

**Stack:** JavaScript (offline web app) · Flutter / Dart · WebAssembly geometry kernel (Manifold) · three.js · Claude (API and Claude Code) · open-source image-to-3D models

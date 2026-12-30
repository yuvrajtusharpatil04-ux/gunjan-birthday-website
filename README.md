# Gunjan — an interactive birthday surprise

A responsive, eleven-scene birthday experience made by Natthu for Gunjan. Built with HTML, CSS and vanilla JavaScript; no build step or dependencies.

## Run locally
Open `index.html` in a modern browser. For the smoothest local preview, use VS Code Live Server or run `python -m http.server` from this folder.

## Personal media
The 15 gallery photographs and one sender portrait are in `assets/images/` and are referenced by their original filenames. Keep those filenames unchanged. The gallery uses contained image frames to avoid stretching; the two feature photographs use cover framing.

Optional music: place an audio file you have permission to use at `assets/audio/background-music.mp3`. Music starts when the visitor opens the birthday gift box and can then be paused or resumed using the music control. If the file is absent, the control reports that it is missing and the rest of the site works normally.

## GitHub Pages deployment
1. Create a new GitHub repository (public, or private if your plan supports Pages).
2. Upload the contents of this folder so `index.html` is at the repository root.
3. Commit and push to the `main` branch.
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**, select **main** and **/(root)**, then save.
6. Wait for the Pages deployment to finish. Open the URL shown in the Pages panel.

All project asset references are relative, so the site works from a GitHub repository subpath. No backend, package install, or build command is required.

## Project structure
```
digital-birthday-surprise/
├── index.html
├── README.md
├── css/style.css
├── js/script.js
└── assets/
    ├── images/  (15 gallery photographs plus sender portrait)
    └── audio/   (optional background-music.mp3)
```

## Accessibility and notes
Semantic sections, keyboard-operable buttons, visible focus indicators, descriptive image text, a keyboard-dismissible photo viewer, and reduced-motion support are included. The written birthday letter is preserved in full. External Google Fonts are optional; system fallbacks are provided.

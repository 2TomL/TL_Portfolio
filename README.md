# TL Portfolio

A responsive personal portfolio for Tom Lamers, built with HTML, CSS, and vanilla JavaScript. The site presents design and development work through an animated 3D navigation cube, project and design galleries, a small Snake game, contact details, and a SoundCloud player.

## Author

Created and designed by Tom Lamers.

## Features

- Animated liquid background and 3D navigation cube.
- About section with an interactive, pixel-style portrait and skills.
- Project gallery with descriptions, preview images, and optional live, GitHub, and video links.
- Design gallery with project previews and an image lightbox.
- Snake game with keyboard and touch controls.
- Contact links and a Formspree contact form.
- SoundCloud player available as a desktop pop-up and an embedded mobile section.
- Responsive layouts and a dedicated mobile navigation menu.

## Requirements

- A modern browser with JavaScript modules, Canvas, CSS animations, and WebGL support.
- A local or hosted HTTP server. Opening `index.html` directly as a `file://` URL may prevent the JavaScript module and external integrations from loading correctly.
- An internet connection for the hosted liquid-background library, SoundCloud player, and Formspree form.

There is no build step, package installation, or local backend.

## Run locally

### VS Code Live Server

Open the project folder in VS Code and start the Live Server extension from `index.html`. The workspace settings configure port `5502`.

Alternatively, use any static server that serves `.js` files with a JavaScript MIME type, then open the local URL it provides.

## Using the portfolio

### Desktop

- Click a face on the 3D cube to open its section.
- Drag the cube to rotate it; click the home face to return to the start.
- Use the record button to open the SoundCloud pop-up.
- Use the gallery arrows or dots to browse projects and design collections.
- Click a design preview to open its slideshow. Use the arrow buttons or `Escape` to close it.
- Play Snake with the arrow keys.

### Mobile

- Open the navigation with the menu button, then choose a section. Choose **HOME** to return to the cube.
- The menu can scroll on short or landscape screens.
- Open **MIXES** from the mobile menu or the music link in About.
- Swipe project and design previews horizontally. In Snake, swipe on the game board to change direction.
- Content sections scroll vertically when they do not fit on screen.

## Project structure

```text
.
├── index.html              # Main page markup and portfolio content
├── app.js                  # Navigation, animations, galleries, Snake, and portrait
├── style.css               # Main layout, responsive rules, and animations
├── soundcloud-popup.html   # Standalone SoundCloud player page
├── soundcloud-popup.js     # SoundCloud mixes and player controls
├── soundcloud-popup.css    # Player-specific styles
├── assets/
│   ├── grafics/             # Design-gallery source images
│   ├── icons/               # Skill and interface icons
│   ├── projects/            # Project preview images
│   └── videos/              # Project videos
└── .vscode/
    └── settings.json        # Workspace Live Server port
```

## Updating content

- **Projects:** Edit the `projects` array in `app.js`. Each entry supplies a name, description, image, and optional live, GitHub, video, or background-size values. Keep image paths relative to the project root.
- **Design portfolio:** Edit the `designProjects` array in `app.js`. Each item has a name, description, and list of image paths. Add the source images under `assets/grafics/`.
- **SoundCloud mixes:** Edit the `mixes` array in `soundcloud-popup.js`. Use valid SoundCloud profile, track, or playlist URLs.
- **Contact form:** The form in `index.html` posts to Formspree. Replace its `action` URL with the endpoint for the form you want to receive submissions.
- **Contact and social links:** Update the corresponding links in the contact section of `index.html`.
- **Images and icons:** Add files under `assets/` and reference them with paths relative to the project root.
- **Appearance and animations:** Edit `style.css`; the inline SVG illustrations for the cube navigation are in `index.html`.

## External services

- The liquid background imports `threejs-components` from jsDelivr in `app.js`.
- SoundCloud embeds use SoundCloud's hosted widget and Widget API.
- The contact form relies on Formspree.

These features may be unavailable when offline, blocked by browser privacy settings, or not configured for a deployed domain. The portfolio itself is static and does not require a server-side application.

## Validation

There is no automated test suite or package manifest in this repository. Basic local checks can be run with:

```powershell
node --check app.js
node --check soundcloud-popup.js
git diff --check
```

For manual checks, open the site on desktop and a narrow mobile viewport; visit each section, try the project and design controls, test Snake with keyboard and touch, open the SoundCloud player, and submit the contact form only when its Formspree endpoint is configured.

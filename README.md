# SuperMini

SuperMini is a browser-based platform game built around a simple loop: jump across procedurally generated platforms, avoid hazards and collect memes.

The game runs directly in the browser from a single HTML file. No package installation or build step is required.

## Gameplay

- Navigate an endless sequence of platforms.
- Avoid hazards and try to keep the run going.
- Collect meme items to increase the score and build combos.
- Pick up temporary power-ups, including magnet, shield and boost effects.
- Track distance, current score and best score.
- Switch between visual themes as the run progresses.

## Personalisation

The in-game menus allow players to upload custom character images and meme images. The game stores its best score locally in the browser; uploaded assets and settings are handled by the browser-side storage layer.

## Run locally

1. Clone or download this repository.
2. Open `index.html` in a modern desktop browser.
3. Start a new game from the main menu.

There is no server or build pipeline in the current repository.

## Implementation

The current project is a self-contained HTML, CSS and JavaScript application. The game loop, canvas rendering, input handling, menus, scoring and asset management are implemented in `index.html`.

## Project status

This is a small browser-game project. Contributions can focus on gameplay balance, input accessibility, performance and additional customisation options.

## License

No open-source license is currently specified. All rights remain with the repository owner unless a license is added.

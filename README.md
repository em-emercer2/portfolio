# Elizabeth Mercer: developer portfolio

My portfolio site. It's one page of plain HTML, CSS and JavaScript, with no framework and no build step.

## What's on it

- **PixlFish, in the browser.** The pixel art canvas at the top works, so go ahead and draw on it. It's based on [PixlFish](https://github.com/emercer2/PixlFish), a JavaFX app I made at university.
- **Artists First.** A closer look at [artistsfirst.ca](https://www.artistsfirst.ca), the platform I built to give artists a home that blocks AI scrapers.
- **More projects.** Memory Game, Task App, Expense Tracker, PixlFish and Connect 4.
- **Experience, skills and contact links.**

## Run it

Open `index.html` in a browser.

To use a local server instead:

```bash
npx serve
```

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole site: content, styles and script |
| `*.webp` | Screenshots and the PixlFish tool icons |

## How the PixlFish canvas works

The drawing screen is rebuilt from my Java classes using two HTML canvases.

- **Drawing:** pencil and eraser with adjustable sizes, plus a grid you can turn off
- **Colour:** a colour wheel, transparency and recent colours
- **The fish:** my original logo, stored as a 30 by 20 grid of letters, one per pixel
- **Keyboard:** arrow keys move around the canvas and space draws

The desktop app also has PNG export, a help screen and custom canvas sizes. Those aren't in this version.

## Accessibility

- Light and dark themes that follow your device
- Works on phones and with a keyboard
- Text set in Atkinson Hyperlegible, a font designed to be easy to read
- Animation and smooth scrolling turn off if your device asks for reduced motion

## Deploy

The site is static, so any host works. On Vercel, set the framework to **Other** and leave the build settings empty.

## Credits

Designed and built with Claude. The PixlFish logo, layout sketches and Keep Arting artwork are mine, so please don't reuse them or use them for AI training.

## Contact

[LinkedIn](https://www.linkedin.com/in/em-elizabeth-mercer) · [GitHub](https://github.com/emercer2)

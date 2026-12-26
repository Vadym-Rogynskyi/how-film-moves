# Nothing Is Moving

Film is a stack of still pictures. Draw eight of your own, spin them, and find out what your brain does in the gaps.

**Live site:** https://vadym-rogynskyi.github.io/how-film-moves/

![Screenshot of Nothing Is Moving](cover.jpg)

## What it does

- Eight-frame flipbook with onion skin
- Spinning zoetrope built from your drawings
- Frame-rate slider on a running bird
- Backwards wagon wheel
- No flashing images anywhere, on purpose

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.

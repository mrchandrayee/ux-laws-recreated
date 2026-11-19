# UX Laws in Action — video recreation

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-blue?style=for-the-badge&logo=github)](https://mrchandrayee.github.io/ux-laws-recreated/)
[![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org) [![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org) [![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](./LICENSE)

A responsive, interactive front-end recreation based on the visible screens in the supplied 97-second video.

## Run locally

No build step or package installation is required.

1. Extract the ZIP.
2. Open `index.html` in a modern browser.

For a local HTTP server (optional):

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Included

- Six law demonstrations visible in the video: Closure, Figure-ground, Banner blindness, Parkinson’s law, Connectedness, and Choice overload.
- Previous/next navigation, clickable progress segments, keyboard arrows, and touch swipe navigation.
- Interactive postcode input demo and selectable choice cards.
- Responsive dark UI with blue accents, grid texture, comparison cards, and animated slide transitions.

## Accuracy notes

The supplied video shows animated UI examples and slide text, not a source-code editor or readable source files. This project is therefore a clean-room implementation of the visible design and interactions, not the original creator's source code. The closing slide mentions 24 laws in four parts, but only six individual law demonstrations are legible in this video; this recreation does not invent the other 18.

The postcode example is a front-end interaction only. A real address lookup requires a postcode/address API and credentials.

## 👨‍💻 Author

**mrchandrayee** · [GitHub](https://github.com/mrchandrayee)

## 📄 License

[MIT License](./LICENSE)

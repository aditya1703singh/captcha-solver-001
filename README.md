# Captcha Viewer (Human-in-the-loop)

MIT-licensed, single-page web app that displays a CAPTCHA image from a provided URL and lets a human transcribe it. It is intended for accessibility, QA, and demo purposes, not for bypassing security protections.

Note: This project does not provide automated CAPTCHA solving. CAPTCHAs are explicitly designed to prevent automated access; attempting to bypass them can be unethical or unlawful. This tool only renders the image and records human input.

## Overview

- Loads a CAPTCHA image from a query parameter `?url=...` or defaults to the included `sample.png`.
- Presents a simple input box for a human to type the characters they see.
- Provides a 15-second timer prompt to encourage quick manual transcription.
- Zero build tooling; runs entirely in the browser.

## Setup

- No build steps required.
- Files:
  - `index.html` — Main SPA.
  - `sample.png` — Default sample image (provided as attachment in this challenge).
- The app is MIT licensed (see License section below).

To run locally:
1. Open `index.html` in any modern browser, or
2. Serve the folder with a static server (recommended to avoid CORS/caching issues):
   - Python: `python3 -m http.server 8080`
   - Node (serve): `npx serve -l 8080`
   - Then visit: `http://localhost:8080/`

## Usage

- Load a specific image by visiting:
  - `index.html?url=https://captcha.com/images/captcha/botdetect3-captcha-blackoverlap.jpg`
- Or paste a URL in the input at the top and click “Load”.
- Type the characters you see into the input field and press Enter.
- Your entered solution is displayed in the “Solved text” panel.
- Use “Reload” to refresh the image (adds a cache-busting query param).

Notes:
- Some hosts may block cross-origin image loads. If an image does not appear, it may be due to remote server CORS policies or hotlinking protection.
- This app does not attempt to automatically interpret or solve captchas; it relies on a human user to transcribe the content.

## License (MIT)

Copyright (c) 2025 Captcha Viewer contributors

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the “Software”), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED “AS IS”, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
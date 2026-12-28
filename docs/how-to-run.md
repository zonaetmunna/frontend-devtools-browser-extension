# How to run

Last checked: 28 Dec 2026 (by reading the code; not run)

## 1. Tools

- Node.js 18+ (20 LTS recommended). Check: `node -v`
- npm (comes with Node)
- Chrome or Edge 114+

## 2. Install and build

```bash
git clone https://github.com/zonaetmunna/frontend-devtools-browser-extension.git
cd frontend-devtools-browser-extension
npm install
npm run dev          # writes dist/ and watches for changes
```

No `.env` is needed.

## 3. Load in the browser

1. Open `chrome://extensions` (or `edge://extensions`).
2. Turn on Developer mode.
3. Click "Load unpacked" and pick the `dist/` folder.
4. Click the toolbar icon, or press `Ctrl+Shift+K` (`Cmd+Shift+K` on Mac). The side panel opens.

## 4. After you change code

- Side panel and options page update by themselves (HMR).
- If you change `src/manifest.ts`, `src/background/`, or `src/content/`: click the reload button on the extension card, then reload the web page.

## 5. Production build and zip

```bash
npm run build        # typecheck + build to dist/
cd dist && zip -r ../frontend-dev-toolkit-1.0.0.zip . && cd ..
```

`manifest.json` must be at the root of the zip. Store steps: [../DEPLOY.md](../DEPLOY.md).

## Troubleshooting

- A page tool says "couldn't reach the page": reload the tab after loading or reloading the extension.
- Page tools do nothing on `chrome://`, `about:` or Chrome Web Store pages: browsers block extensions there.
- Shortcut does not work: another extension uses it. Change it at `chrome://extensions/shortcuts`.
- Debug the background worker: `chrome://extensions` > this extension > "service worker" > Inspect.

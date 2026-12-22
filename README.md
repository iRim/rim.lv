# rim.lv

Personal portfolio and resume site built with Vue 3 and Vite.

## Development

```sh
npm install
npm run dev
```

## Build and resume exports

```sh
npm run build
```

Start the preview server in one terminal:

```sh
npm run preview -- --host 127.0.0.1 --port 4173
```

With the server running, generate and verify the resume PDF in another terminal:

```sh
node prerender.js
node update-sitemap.js
node generate-pdf.js
node verify-build.js
```

The portfolio links to one resume at `/Ihor_Rusenko_Resume.pdf`. The internal `/pdf.html` renders the single-column Vue template. Playwright prints it once on A4. CI removes the internal HTML entry after verification.

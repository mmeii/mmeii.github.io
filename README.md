# Portfolio

This repository now contains the source for the IAMMEI portfolio built with React and Vite.  

## Getting Started

```bash
npm install
npm run dev   # start local dev server
npm run build # create production bundle in dist/
```

The static assets (images, favicon, and `_redirects`) live in `public/` so they are copied directly into the production build.

## Deployment

The site is hosted on Cloudflare Workers (static assets) at https://iammei.com, configured in `wrangler.jsonc`.
Cloudflare Workers Builds is connected to this repo: every push to `main` builds (`npm run build`) and deploys
automatically; other branches get preview URLs. To deploy by hand: `npm run deploy`.

`public/_redirects` forwards old project demo paths (`iammei.com/<repo>/`) to their GitHub Pages copies at `mmeii.github.io/<repo>/`.

## License

Copyright (c) Mengmei Tu. All rights reserved.

Licensed under the [MIT](LICENSE) license.

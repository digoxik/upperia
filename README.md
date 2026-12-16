# Upperia Studio

Bilingual digital studio website with an interactive WebGL sculpture.

## Local development

Open `public/index.html` in a browser. WebGL is used when available, with an SVG fallback.

## Cloudflare Workers

Deploy static assets using the included Wrangler configuration.

```sh
npx wrangler deploy
```

For automatic deployments, connect this GitHub repository to a Cloudflare Workers Builds project. Set the production branch to `main` and the deploy command to `npx wrangler deploy`.

## Contact

The contact area currently copies an inquiry to the clipboard for preview purposes. Connect a real email or form endpoint before running ads.

## Design

Original layout and sculpture generated in code. The featured AMGBooking artwork is an illustrative concept.

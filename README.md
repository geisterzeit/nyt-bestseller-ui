# NYT Bestseller React Application

A React and Tailwind CSS app displaying six New York Times Best Seller lists from December 20, 2026. The [archived NYT data](https://github.com/cm-fy/best-sellers-nyt-cache/blob/8cfafb388d2d8d254f268af2e2156596bc089115/nyt/overview.json) is bundled in [src/books.json](src/books.json). The lists are static and require no API key.

![Screenshot](https://i.postimg.cc/cLWTf9Kv/image.png)

[View the site on GitHub Pages](https://geisterzeit.github.io/nyt-bestseller-ui/)

## Deployment

GitHub Actions publishes the site on pushes to `master` and manual runs of the Pages workflow.

For local development use Node 22 and Yarn Classic. Run `yarn install --frozen-lockfile`, then `NODE_OPTIONS=--openssl-legacy-provider yarn start`.

# LeaseLens — Marketing Site

Live: https://leaselens.hlenterprises.com.np

LeaseLens is a tenant-side CAM and commercial lease overcharge audit platform.

- Product app: https://app.hlenterprises.com.np
- One-click read-only demo: https://app.hlenterprises.com.np/?demo=1
- Full application source: https://github.com/Kayos-h/cam-guard
- Company: https://hlenterprises.com.np

## Hosting

The site is served by the Cloudflare Worker `leaselens-site` on the custom domain
`leaselens.hlenterprises.com.np`. The Worker reads the static files from this repository's `main`
branch through GitHub raw. No local server is required.

## Updating

Push changes to `main`. The Worker serves the new content on the next uncached request.
The canonical source lives in `sites/leaselens/` in the main application repository.

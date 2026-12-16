# HCFL Asset URL

This repository configures the public asset URL for Hillsborough County. Netlify serves it at:

**Base URL:** <https://assets.hcfl.gov>

The `/v1/*` route is intended to mask the Contentstack origin: Netlify fetches the asset from Contentstack and serves the response through `assets.hcfl.gov`, so the browser's URL remains on the HCFL domain. The site does not store or build asset files. Routing rules are defined in [`netlify.toml`](./netlify.toml).

## Routing

| Request path | Netlify behavior | Upstream / destination |
| --- | --- | --- |
| `/` | Permanent redirect (`301`) | <https://hcfl.gov/> |
| `/v1/*` | Rewrite/proxy (`200`, forced) | `https://assets.contentstack.io/v3/assets/:splat` |

For example, the client requests:

```text
https://assets.hcfl.gov/v1/123/abc/image.jpg
```

Netlify retrieves the matching asset from:

```text
https://assets.contentstack.io/v3/assets/123/abc/image.jpg
```

The response is served through `assets.hcfl.gov`; the browser is not redirected to the Contentstack URL. The `:splat` placeholder represents the part of the request path matched by `*`. The `/` rule is separate: visiting the base URL redirects to the county website. Do not change its destination to `https://assets.hcfl.gov/`, which would create a redirect loop.

## Deploying

1. Connect this repository to a Netlify site and deploy the repository root. No build command or generated publish directory is required; the routing configuration is in `netlify.toml`.
2. Add `assets.hcfl.gov` as the site's custom domain in Netlify.
3. Configure the domain's DNS records as instructed by Netlify, and wait for Netlify to provision HTTPS.
4. Confirm the custom domain is the intended production domain. The root route uses a permanent (`301`) redirect, which browsers and intermediaries may cache.

Deploy previews and other Netlify domains can be used to check configuration changes before production. Verify the final routing on the custom domain after deployment.

## Testing

For testing without relying on the `assets.hcfl.gov` DNS subdomain, use the Netlify site directly at <https://hcfl-gov-assets.netlify.app>. This URL exercises the same app routing and asset functionality.

Check the root redirect and a representative asset response:

```sh
curl -sS -o /dev/null -D - https://assets.hcfl.gov/
curl -sS -D - -o /dev/null https://assets.hcfl.gov/v1/123/abc/image.jpg
```

The root response should have a `301` status and a `Location` header for `https://hcfl.gov/`. The asset request should return the upstream asset response without a `Location` header pointing to `assets.contentstack.io`; the browser should continue to show the `assets.hcfl.gov` URL. Use a valid asset path when testing.

## Changing routing

Edit the relevant rule in `netlify.toml` and deploy the change through Netlify. Keep `/v1/*` as a rewrite (`status = 200`) to preserve the masked URL; changing it to a redirect status exposes the Contentstack URL to clients. Keep the `/` destination outside the `assets.hcfl.gov` origin to avoid a redirect loop. Test routing changes on a deploy preview or another non-production URL first; cached `301` responses can make browser testing misleading.

# HCFL Assets Redirects

This repository configures the public asset URL for Hillsborough County. Netlify serves the site at:

**Base URL:** <https://assets.hcfl.gov>

The site is a redirect layer; it does not host or build asset files. Redirect rules are defined in [`netlify.toml`](./netlify.toml).

## Redirects

| Request path | Redirect destination | Status |
| --- | --- | --- |
| `/` | <https://hcfl.gov/> | `301` permanent |
| `/v1/*` | `https://assets.contentstack.io/v3/assets/:splat` | `301` permanent |

For example, a request to:

```text
https://assets.hcfl.gov/v1/123/abc/image.jpg
```

redirects to:

```text
https://assets.contentstack.io/v3/assets/123/abc/image.jpg
```

The `:splat` placeholder represents the part of the request path matched by `*`. The `/` rule is for the base URL only; it redirects to the county website. Do not change its destination to `https://assets.hcfl.gov/`, which would send visitors back to the same URL.

## Deploying

1. Connect this repository to a Netlify site and deploy the repository root. No build command or generated publish directory is required; the redirect configuration is in `netlify.toml`.
2. Add `assets.hcfl.gov` as the site's custom domain in Netlify.
3. Configure the domain's DNS records as instructed by Netlify, and wait for Netlify to provision HTTPS.
4. Confirm the custom domain is the intended production domain before using the permanent (`301`) redirects. Browsers and intermediaries may cache permanent redirects.

Deploy previews and other Netlify domains can be used to check configuration changes before production. Verify the final redirects on the custom domain after deployment.

## Testing

Check the response headers for the base URL and a representative asset path:

```sh
curl -sS -o /dev/null -D - https://assets.hcfl.gov/
curl -sS -o /dev/null -D - https://assets.hcfl.gov/v1/123/abc/image.jpg
```

Each response should have a `301` status and a `Location` header matching the corresponding destination above. To follow the redirect and inspect the final response, add `-L` to the `curl` command.

## Changing redirects

Edit the relevant rule in `netlify.toml` and deploy the change through Netlify. Keep the `/` destination outside the `assets.hcfl.gov` origin to avoid a redirect loop. When changing a permanent redirect, test on a deploy preview or another non-production URL first; previously cached `301` responses may make browser testing misleading.

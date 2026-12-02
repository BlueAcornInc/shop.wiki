### Two paths through the system

**When an operator saves a mapping**, GitHub Actions validates the request and deploys the shared Cloudflare Worker with a per-label setting. For Crown, `FRONT_DOOR_CROWN` selects `crown--scg-crown--blueacorninc.aem.live`. The workflow retains other managed settings. Each dispatch changes one label.

**When a visitor opens a link**, proxied DNS and the wildcard route `*.blueacornici.shop/*` send the request to `shop-edge`. The initial managed front door returns a 302 to the selected Adobe origin and carries the path and query string across. Adobe enforces site sign-in. A reverse proxy instead fetches Adobe content on the visitor's behalf so the storefront can keep the branded address. That mode needs an explicit visitor-access decision and a site-specific Adobe origin credential for a protected site.

| Layer | What it owns | Inspect |
| --- | --- | --- |
| GitHub Actions | Operator form, validation, production deploy and verification | [Workflow and runs](https://github.com/BlueAcornInc/shop/actions/workflows/shop-edge.yml) |
| Cloudflare | DNS, wildcard route, Worker code and runtime configuration | [Worker settings](https://dash.cloudflare.com/4da24aad5f1b56c114276873273ec02a/workers/services/view/shop-edge/production/settings) · [Worker source and route configuration](https://github.com/BlueAcornInc/shop/tree/main/tools/edge) |
| Adobe Edge Delivery Services | Published pages, storefront code and site access | [Published Crown origin](https://crown--scg-crown--blueacorninc.aem.live/) · [Crown storefront branch](https://github.com/BlueAcornInc/shop/tree/crown) |
| Document Authoring and Commerce | Authored content in `blueacorninc/scg-crown` and product data in Sandbox 1, US view `crown_poc_us` | [Authoring root](https://da.live/#/blueacorninc/scg-crown) · [Environment map](https://github.com/BlueAcornInc/scg-crown#environment-map) |

### Crown provisioning status

The branded address currently redirects to Adobe. The Worker now has a Crown-specific origin credential, `AEM_TOKEN_SCG_CROWN`. In the December 2 check, the published origin returned 200 with that credential and 401 without it. The December 2 Sidekick test used a non-caching pass-through on the exact Crown hostname with the shared origin credential disabled. With Crown registered in Edge Sidekick and the custom host configured and trusted, the toolbar recognized the signed-in author. The WP 3200 document returned 200 on Adobe and 401 on the branded hostname. The Worker received no visitor site credential on the branded request. The test settings were removed. Use the redirect for demos that rely on Adobe sign-in.

### Initial setup for a maintainer

1. Publish an EDS live origin and verify a product link there. Identify the audience and sign-in requirements.
2. In Cloudflare, confirm proxied DNS and the shared Worker route cover the label. Named exceptions for `apps` and `staging` remain separate. Existing wildcard coverage usually handles a new demo label.
3. In GitHub, configure **Settings → Environments → shop-edge-production** with `CLOUDFLARE_ACCOUNT_ID` and `CLOUDFLARE_API_TOKEN`. Scope the token to the Worker and zone it manages. The GitHub deployment token and an Adobe origin site token serve different purposes.
4. Give the operator repo write access. Use the [management runbook](Shop-subdomain-management) to register and test the label. Site authoring and Commerce access are separate.

[Adobe site authentication and custom CDN setup](https://www.aem.live/docs/authentication-setup-site)

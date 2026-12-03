Use the [Shop front door workflow](https://github.com/BlueAcornInc/shop/actions/workflows/shop-edge.yml) to add, retarget, or remove a demo address under `blueacornici.shop`. Operators need write access to **BlueAcornInc/shop**. GitHub uses the production environment's credential for the deployment.

### Run the workflow

Choose **Run workflow** and select **main**. Fill in one row's inputs below and submit.

| Change | Subdomain | Origin URL | Remove subdomain |
| --- | --- | --- | --- |
| Add Crown | `crown` | `https://crown--scg-crown--blueacorninc.aem.live/` | Off |
| Retarget an existing label | Its current label | HTTPS root URL of the new published BlueAcornInc EDS storefront | Off |
| Remove Crown | `crown` | Leave blank | On |

Enter only the label. The workflow accepts a published `.aem.live` root with no path or query. The apex, `apps`, and `staging` are reserved. To undo a change, run the form again with the previous origin. Record that URL before retargeting. Removing a mapping makes the demo address return HTTP 404 and leaves the Adobe site published.

### Verify a change

1. Open the new run. **validate** tests and packages the Worker. **deploy** checks the inputs, applies the change, and tests the selected address.
2. Open [Crown home](https://crown.blueacornici.shop/) and the [WP 3200 product](https://crown.blueacornici.shop/products/crown-poc-wp-3200-electric-pallet-jack/CROWN-POC-WP3200?rum=off). Confirm the intended storefront and product. The [first verified Crown deployment](https://github.com/BlueAcornInc/shop/actions/runs/46982107370) is a working redirect example.
3. If deployment fails, open the first failed step. An invalid origin is an input issue. A Cloudflare 403 during **Apply subdomain change** calls for the platform maintainer to check the credential in `shop-edge-production`, its **Individual Workers / Editor** grant on `shop-edge`, and zone read and route-write permissions on `blueacornici.shop`.
4. If the address opens but the SKU or price is wrong, check the Crown store view and the published Commerce configuration. Re-running the mapping deploys the same destination.

[How Shop routing works](Shop-edge-architecture) · [Crown environment map](https://github.com/BlueAcornInc/scg-crown#environment-map)

### Crown access on phones and tablets

Open [Build My Truck](https://crown.blueacornici.shop/build-my-truck) on a phone, tablet or desktop. Enter your approved work email and use the PIN from Cloudflare. The **Crown sandbox reviewers** policy includes Doug, Tera, Patrick, Tyler, Gary and Scott. The application is scoped to the Crown hostname and uses an eight-hour session. Authors can open [Crown preview](https://crown--scg-crown--blueacorninc.aem.page/) with Sidekick.

To change who can sign in, edit the named policy in Cloudflare One. The GitHub front-door action manages the destination. [Shop reviewer setup and rollback instructions](https://github.com/BlueAcornInc/shop/blob/main/docs/cloudflare.md#crown-reviewer-sign-in)

### Deliver content under different (sub)domain
_This is the current implementation_

The static HTML is served by a webserver on the same host the build runs on, under a sibling subdomain of the Nextcloud instance: build requests go to `https://publish.codecodecode.org`, pages are served under `https://publish.codecodecode.org/sites/<slug>`, and Nextcloud lives at `https://cloud.codecodecode.org`. These are different origins but the same site (`codecodecode.org`), which carries some risk. Our lines of defence against XSS:

* All Nextcloud cookies (session, remember-me and `__Host-` marker cookies) are scoped to `cloud.codecodecode.org`, so the browser never sends them to `publish.codecodecode.org` and scripts on published pages cannot read them.
* JavaScript entering the rendered HTML is an edge case: an attacker would need to bypass `HTMLPurifier`, and attachments that browsers execute (`.js`, `.html`, `.svg`) are not published.
* nginx will send `Content-Security-Policy: script-src 'self'` and `X-Content-Type-Options: nosniff`, so browsers refuse inline or foreign scripts and won't run attachments as scripts.

We want to discuss with you which attack paths remain here and how we can increase our mitigation measures.

### Deliver content under same (sub)domain
_This is a planned implementation_

Probably the bigger problem: we are an internal building option in nextcloud. Static sites are then built within and served via Nextcloud, i.e. under the same origin as the Nextcloud instance (e.g. `https://cloud.codecodecode.org/…`). That removes the serving separation described above, and the build separation too if the pages are also built inside Nextcloud:

* **Serving**: a published page and Nextcloud share one origin. A script that gets into a page (an `HTMLPurifier` bypass is still required) runs with the visitor's Nextcloud session and can act as that user, including admin functions if the visitor is an admin.
* **Building** (only if the build runs inside Nextcloud): the build code runs with Nextcloud's own privileges (configuration with database credentials and secrets, data directory) instead of in an isolated worker container, so a bug there hits Nextcloud directly.

Two questions decide what this setup looks like and which mitigations are available:

a) Does the SSG process run inside the Nextcloud environment, or externally in our publish service with the rendered HTML pushed back to Nextcloud? Pushing back keeps the build isolated, but Nextcloud then receives HTML it has to treat as untrusted, and we'd also might wanna have additional means of authenticating against the Nextcloud.

b) Does the Nextcloud administrator control the webserver configuration (own server or VM), or is it a managed instance without server access (e.g. Hetzner managed service)? Without that access only Nextcloud itself can send security headers, so the pages would have to be served through Nextcloud rather than as static files.

We want to discuss with you the most likely attack paths that open up here and which defences are worth it.

This internal building and serving the static pages is targeting people that run/use very small nextcloud setups (on home servers, one-click instances on Hetzner etc.). There the content is usually written by a small, trusted group. Still, every account that can edit a published static site and gets compromised can be a risk for the instance running our publish feature with internal building enabled.

As an mitigation meassure we want to inform the Nextcloud instance admins about the potential risks when using internal building and serving on the same domain via the Admin UI. How would you - as security-aware users of software - expect to be notified about potentially dangerous configurations you've set in a software?

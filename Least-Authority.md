## Nextcloud Collectives + Publish in a Nutshell
The project at scope extends the Nextcloud App "Collectives". Collectives lets Nextcloud users collect and manage shared knowledge in a markdown wiki. Our addition will enable users to easily generate static HTML out of a selectable set of collective (markdown) pages and have the static HTML be served under a partly custom URL.

For that we've developed two external services (symfony) and a library (vanilla PHP) helping to manage the lifecycle of CUD (Create, Update, Delete) operation for a given static site inside a dockerized environment.

### How it works
The following step-by-step formula describes the process of generating a new static website from collective contents. You may find it useful to consult this flowchart during reading:

<img width="1000" height="1568" alt="Publishing a collective (story + infrastructure)@1x" src="https://github.com/user-attachments/assets/2dd586d4-e370-4bfb-a9a0-d8aba0e184e0" />

<enter demo-day graphic here>

You can find an in-depth description of steps 1-3 here: https://github.com/nextcloud-publish/publish/wiki/How-it-works

#### 1. Content generation
This step happens inside Nextcloud Collectives. One or more people create a collective and add / edit / delete markdown pages and subpages. Over time a tree of markdown formated content is being produced.

#### 2. SSG initialisation
At some point people having access to a collective decide to publish the current state as a static website. They click the "Publish Website" button from the menu and enter some basic data necessary for the release

* The selection of pages to be rendered and published
* The page's title
* The page's slug (which is the suffix appended to the base URL)

After submission a job is being enqueued inside Nextcloud which is responsible for gathering and wrapping the selected content into a tar.gz archive which is made available for download via a dedicated URL.

#### 3. SSG process
In its current implementation the rendering of the markdown is being performed inside an external environment. Also serving the static HTML is being done there. The API service takes the initial building request, validates the input payload and if successful places a job into the job queue (currently rabbitmq used as message broker - will likely be replaced with postgresql). Also a database record is created which is used to keep track of the build status (pending || failed || published) as well as the static site id and some meta data (title, slug, etc.).

An instance of publish-worker picks up the message from the queue and processes the markdown making use of a custom static site generation library based on league/commonmark. During this phase a lot is happening

* preprocessing: the worker downloads the archive and unpacks it with `tar`, then rejects it if it has no `.md` file. `ssg-library` scans the folders into a page tree (ignoring symlinks and dotfiles), copies only allow-listed attachment types, cleans the Markdown (BOM, NUL bytes, line endings, invalid UTF-8) and converts Nextcloud's callout and multiline-table syntax to HTML.
* rendering: league/commonmark turns each page into HTML with server-side code highlighting, and HTMLPurifier then strips anything unsafe (scripts, external or root-relative embeds) since raw HTML is allowed in the Markdown. JavaScript from authors never reaches the output: `<script>` tags, event-handler attributes (`onclick=…`) and `javascript:` links are removed by HTMLPurifier, and attachments that run as script in a browser (`.js`, `.html`, `.svg`) are not copied. The only JS on a published page is the library's own `theme.js` and `nav.js` (light/dark toggle, mobile menu). The library wraps each page in a theme layout (`wiki` or `topnav`) with navigation and writes it as `<slug>/index.html`.

#### 4. HTML delivery
Everything is placed into a single folder that is bind-mounted from the host system into the worker and served by nginx at `<publish base URL>/<slug>/`. All status notification returned to Nextcloud collectives is being done by publish-worker service which has access to the internet and is also ablet to perform database operations.

### Project Structure
The project is being resembled by several repos containing code and documentation for each of the services / components described above

* Nextcloud collectives: https://github.com/nextcloud/collectives (current feature branch: https://github.com/nextcloud/collectives/pull/2769)
* Publish API service: https://github.com/nextcloud-publish/publish
* Publish worker service: https://github.com/nextcloud-publish/publish-worker
* SSG library: https://github.com/nextcloud-publish/ssg-commonmark



## Security assessment + Current mitigation
### Threat Model: Build Process
We process user input in various places. Where? and how do we mitigate

### Processing Input Tar

### Processing Input Filesystem

### Processing Input html rendering

## Architektur (Security vs Simplicity)
* What options do we have in ether direction

## Threat Model: Deployed pages
We need to discuss the security implications that are opening up under different mechanisms to serve the rendered HTML.

### Deliver content under different (sub)domain
_This is the current implementation_

As described above, the static HTML is served by a webserver on the same host the build runs on, under a sibling subdomain of the Nextcloud instance: build requests go to `https://publish.codecodecode.org`, pages are served under `https://publish.codecodecode.org/sites/<slug>`, and Nextcloud lives at `https://cloud.codecodecode.org`. These are different origins but the same site (`codecodecode.org`), which carries some risk. Our lines of defence against XSS:

* All Nextcloud cookies (session, remember-me and `__Host-` marker cookies) are scoped to `cloud.codecodecode.org`, so the browser never sends them to `publish.codecodecode.org` and scripts on published pages cannot read them.
* JavaScript entering the rendered HTML is an edge case: an attacker would need to bypass `HTMLPurifier`, and attachments that browsers execute (`.js`, `.html`, `.svg`) are not published.
* nginx will send `Content-Security-Policy: script-src 'self'` and `X-Content-Type-Options: nosniff`, so browsers refuse inline or foreign scripts and won't run attachments as scripts.
* The publish API on the same origin accepts only a bearer token in the `Authorization` header, so a page's script has no credentials to use against it.

We want to discuss with you which attack paths remain here and how we can increase our defense.

### Deliver content under same (sub)domain
_This is a planned implementation_

Probably the bigger problem: we are considering letting pages additionally be built within and served from inside Nextcloud, i.e. under the same origin as the Nextcloud instance (e.g. `https://cloud.codecodecode.org/…`). That removes the serving separation described above, and the build separation too if the pages are also built inside Nextcloud:

* **Serving**: a published page and Nextcloud share one origin. A script that gets into a page (an `HTMLPurifier` bypass is still required) runs with the visitor's Nextcloud session and can act as that user, including admin functions if the visitor is an admin.
* **Building** (only if the build runs inside Nextcloud): the build code runs with Nextcloud's own privileges (configuration with database credentials and secrets, data directory) instead of in an isolated worker container, so a bug there hits Nextcloud directly.

Two questions decide what this setup looks like and which defences are available:

a) Does the SSG process run inside the Nextcloud environment, or externally in our publish service with the rendered HTML pushed back to Nextcloud? Pushing back keeps the build isolated, but Nextcloud then receives HTML it has to treat as untrusted, and we'd also might wanna have additional means of authenticating against the Nextcloud.

b) Does the Nextcloud administrator control the webserver configuration (own server or VM), or is it a managed instance without server access (e.g. Hetzner droplet)? Without that access only Nextcloud itself can send security headers, so the pages would have to be served through Nextcloud rather than as static files.

We want to discuss with you the most likely attack paths that open up here and which defences are worth it.

This will be a convenience feature targeting people that administer very small nextcloud setups (on home servers, one-click instances on Hetzner etc.). There the content is usually written by a small, known group, so malicious code is an edge case. Still, every account that can edit a published page, or that gets compromised, becomes a path to everyone who views the pages while logged in, including the admin. We therefore need to inform the Nextcloud instance admins via the UI that they are enabling a potentially dangerous feature. How would you - as security-aware users of software - expect to be notified about potentially dangerous configurations you've set in a software?

## Auth
What is common/ good practise

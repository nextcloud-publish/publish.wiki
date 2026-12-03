## Main Assets

| Asset | Type | Where it lives | Who holds it | Gives whoever has it |
| --- | --- | --- | --- | --- |
| `PUBLISH_API_TOKEN` | Secret | `.env`, publish's environment, Nextcloud's config | publish, Nextcloud | Create, update and delete any site; make publish-worker download from any http(s) URL, private addresses included, and PATCH any public one |
| `content_download_url` | Secret | the request, the queued `BuildJob`, publish-worker's log (`Build started`) | Nextcloud, publish, publish-worker | Download the collective's pages before they are published |
| `callback_status_url` | Secret | the request, the queued `BuildJob` | Nextcloud, publish, publish-worker | Report any status for the site to Nextcloud |
| Nextcloud session token | Secret | the browser of a Nextcloud user who visits a published site | the visitor's browser | Act as that user in Nextcloud |
| Published sites | Data | `sites/<slug>/` | publish-worker writes, the host proxy reads | Write access: change what the collective says under its URL |
| Logs | Data | `logs/publish/`, `logs/publish-worker/`, Sentry | publish, publish-worker, Sentry | Read access: ids, slugs, client IPs and `content_download_url` |
| `static_site` table | Data | Postgres | publish, publish-worker | Write access: change which site holds which slug, and the state of its last operation |
| Collective content | Data | in transit from Nextcloud; `builds/<build_id>/` while a build runs, removed after it | Nextcloud, publish-worker | Read access: the collective's pages before they are published |

## Other Assets

| Asset | Type | Where it lives | Who holds it | Gives whoever has it |
| --- | --- | --- | --- | --- |
| `RABBITMQ_PASSWORD` | Secret | `.env`, publish's and publish-worker's environment | publish, publish-worker | Put any `BuildJob` on `q.builds`, past publish's checks (see below) |
| `POSTGRES_PASSWORD` | Secret | `.env`, publish's and publish-worker's environment | publish, publish-worker, Postgres | Read and change every `static_site` entry: slug ownership, status, build ids |
| `SENTRY_DSN` | Secret | `.env`, both environments | publish, publish-worker | Send events to the Sentry project |

publish and publish-worker share one RabbitMQ user and one Postgres user.

publish-worker does not check a `BuildJob` again: it uses `static_site_id`, `build_id` and `slug`
as directory names as they arrive
([JobWorkspace](https://github.com/nextcloud-publish/publish-worker/blob/main/src/Job/JobWorkspace.php)).
publish is the only check
([StaticSiteController](https://github.com/nextcloud-publish/publish/blob/main/src/Controller/StaticSiteController.php)),
so write access to `q.builds` is write access to the paths publish-worker writes and deletes.

## Systems

| Asset | Protect |
| --- | --- |
| publish-worker containers | They run `tar` and the renderer on content from users; they can write `sites/` and reach the database and the broker |
| The host | It holds `.env`, `sites/` and the logs, and runs every container |
| The domain that serves `/sites/` | Its reputation: published pages are public and carry users' content |
| The Nextcloud server | publish-worker sends it a request per download and callback |
| Availability | A queue that is full or a worker that hangs delays every site's build |

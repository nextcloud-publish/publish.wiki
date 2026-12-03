What publish holds or can reach that is worth protecting. The threat models refer to these by
name. Paths are relative to the deployment directory of the
[sample compose file](https://github.com/nextcloud-publish/publish/blob/main/docker/compose.yaml).

## Secrets

| Asset | Where it lives | Who holds it | Gives whoever has it |
| --- | --- | --- | --- |
| `PUBLISH_API_TOKEN` | `.env`, publish's environment, Nextcloud's config | publish, Nextcloud | Create, update and delete any site; make publish-worker download from any http(s) URL, private addresses included, and PATCH any public one |
| `RABBITMQ_PASSWORD` | `.env`, publish's and publish-worker's environment | publish, publish-worker | Put any `BuildJob` on `q.builds`, past publish's checks (see below) |
| `POSTGRES_PASSWORD` | `.env`, publish's and publish-worker's environment | publish, publish-worker, Postgres | Read and change every `static_site` entry: slug ownership, status, build ids |
| `content_download_url` | the request, the queued `BuildJob`, publish-worker's log (`Build started`) | Nextcloud, publish, publish-worker | Download the collective's pages before they are published |
| `callback_status_url` | the request, the queued `BuildJob` | Nextcloud, publish, publish-worker | Report any status for the site to Nextcloud |
| `SENTRY_DSN` | `.env`, both environments | publish, publish-worker | Send events to the Sentry project |

publish and publish-worker share one RabbitMQ user and one Postgres user.

publish-worker does not check a `BuildJob` again: it uses `static_site_id`, `build_id` and `slug`
as directory names as they arrive
([JobWorkspace](https://github.com/nextcloud-publish/publish-worker/blob/main/src/Job/JobWorkspace.php)).
publish is the only check
([StaticSiteController](https://github.com/nextcloud-publish/publish/blob/main/src/Controller/StaticSiteController.php)),
so write access to `q.builds` is write access to the paths publish-worker writes and deletes.

## Data

| Asset | Where it lives | Protect |
| --- | --- | --- |
| Collective content | in transit from Nextcloud; `builds/<build_id>/` while a build runs, removed after it | Confidentiality until the site is published |
| Published sites | `sites/<slug>/` | Integrity: a changed site speaks for the collective under its URL |
| `static_site` table | Postgres | Integrity: which site holds which slug, and the state of its last operation |
| Logs | `logs/publish/`, `logs/publish-worker/`, Sentry | Confidentiality: they carry ids, slugs, client IPs and `content_download_url` |

## Systems

| Asset | Protect |
| --- | --- |
| publish-worker containers | They run `tar` and the renderer on content from users; they can write `sites/` and reach the database and the broker |
| The host | It holds `.env`, `sites/` and the logs, and runs every container |
| The domain that serves `/sites/` | Its reputation: published pages are public and carry users' content |
| The Nextcloud server | publish-worker sends it a request per download and callback |
| Availability | A queue that is full or a worker that hangs delays every site's build |

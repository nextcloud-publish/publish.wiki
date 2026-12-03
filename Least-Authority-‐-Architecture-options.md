The publish service does:
* provide a [REST API](https://nextcloud-publish.github.io/publish/) to receive build requests
* fetches the content (md files) + assets (images, video) + code (css, templates) as a tarball from the Nextcloud Collectives app
* builds the static site
* reports success/failure
* serve the website via proxy e.g. nginx


We now need to set an architecture which is simple and maintainable and, on the other hand, secure.
Our goal with this counseling is to find out where our compromise sits.

For higher loads we provide the option to have multiple workers via docker replica sets.
These are our two architecture ideas, from simple to most isolated, and the implementation we have today.

In every option, an nginx and a PHP-FPM service serve the publish API, and publish-worker downloads and renders the static sites.
In front, a host proxy terminates TLS and serves `sites/` to visitors and the [API](https://nextcloud-publish.github.io/publish/) to Nextcloud Collectives.

## Simple Architecture

```mermaid
flowchart LR
    nc[Nextcloud] -- "HTTPS: CRUD /static-sites" --> proxy["host proxy (TLS)"]
    visitors[visitors] -- "HTTPS: GET /sites/<slug>" --> proxy
    proxy -- "HTTP: 127.0.0.1:8080" --> gateway["nginx-fpm-gateway (nginx)"]
    gateway -- "FastCGI: TCP 9000" --> publish["publish (PHP-FPM)"]
    publish -- "Postgres TCP 5432: static_site, messenger_messages" --> pg[(Postgres)]
    pg -- "Postgres TCP 5432: messenger_messages" --> worker["publish-worker × n"]
    worker -- "Postgres TCP 5432: write status, cleanup" --> pg
    worker -- "HTTPS: GET content, PATCH status" --> nc
    worker -- "file write" --> sites[("sites/")]
    proxy -- "file read" --> sites
```

Postgres holds the `static_site` table and the queue, through Symfony Messenger's Doctrine transport.

- Fewest components: no broker to run, update or secure.
- Every worker holds the database password, with full access to the `static_site` table and the
  queue. It also has full access to `builds/` and `sites/`, where the built static sites live.

## Current implementation

```mermaid
flowchart LR
    nc[Nextcloud] -- "HTTPS: CRUD /static-sites" --> proxy["host proxy (TLS)"]
    visitors[visitors] -- "HTTPS: GET /sites/<slug>" --> proxy
    proxy -- "HTTP: 127.0.0.1:8080" --> gateway["nginx-fpm-gateway (nginx)"]
    gateway -- "FastCGI: TCP 9000" --> publish["publish (PHP-FPM)"]
    publish -- "Postgres TCP 5432" --> pg[(Postgres)]
    publish -- "AMQP TCP 5672: q.builds" --> mq[RabbitMQ]
    mq -- "AMQP TCP 5672" --> worker["publish-worker × n"]
    worker -- "Postgres TCP 5432: write status, cleanup" --> pg
    worker -- "HTTPS: GET content, PATCH status" --> nc
    worker -- "file write" --> sites[("sites/")]
    proxy -- "file read" --> sites
```

RabbitMQ holds the queue, Postgres the `static_site` table.

- Every worker holds the database password and the broker password; publish and the workers share
  one user for each.
- A compromised worker can change any entry and put any job on `q.builds`.

## Isolated Architecture

```mermaid
flowchart LR
    nc[Nextcloud] -- "HTTPS: CRUD /static-sites" --> proxy["host proxy (TLS)"]
    visitors[visitors] -- "HTTPS: GET /sites/<slug>" --> proxy
    proxy -- "HTTP: 127.0.0.1:8080" --> gateway["nginx-fpm-gateway (nginx)"]
    gateway -- "FastCGI: TCP 9000" --> publish["publish (PHP-FPM)"]
    publish -- "Postgres TCP 5432" --> pg[(Postgres)]
    publish -- "S3 over HTTP: create bucket" --> minio[(MinIO: one bucket per build)]
    publish -- "AMQP TCP 5672: q.builds" --> mq[RabbitMQ]
    mq -- "AMQP TCP 5672" --> worker["publish-worker × n"]
    worker -- "HTTPS: GET content" --> nc
    worker -- "S3 over HTTP: upload site" --> minio
    worker -- "AMQP TCP 5672: done, failed" --> mq
    mq -- "AMQP TCP 5672" --> result["result worker"]
    result -- "S3 over HTTP: download site, delete bucket" --> minio
    result -- "Postgres TCP 5432: write status, cleanup" --> pg
    result -- "HTTPS: PATCH status" --> nc
    result -- "file write" --> sites[("sites/")]
    proxy -- "file read" --> sites
```

publish creates a MinIO bucket for each build, and temporary credentials that allow only that
bucket (MinIO's STS `AssumeRole` with a session policy); they travel in the build message. A build
worker downloads the content archive from Nextcloud, builds the site in its local scratch space,
uploads it to the bucket through the S3 API and reports done or failed through RabbitMQ. The result
worker downloads the site from the bucket into `sites/`, deletes the bucket, updates the
`static_site` entry and reports the status to Nextcloud. Nothing mounts a bucket, so no container
needs FUSE.

- The process that runs `tar` and the renderer on users' content holds no database password and
  cannot write `sites/`; it sees only its own build's bucket.
- The bucket credentials sit in the build message: in RabbitMQ and in a redelivered message. They
  expire, so the expiry must cover a retry, and they must stay out of the logs.
- Two more components to run, and a second queue between a build and its status.

## Authentication

The same in both options and in today's implementation:

| From | To | How |
| --- | --- | --- |
| Nextcloud | publish API | Bearer token, `PUBLISH_API_TOKEN`. One publish instance serves several Nextcloud servers, and all of them send the same token, so each can create, update and delete the sites of the others |
| publish-worker | Nextcloud | No credentials. `content_download_url` and `callback_status_url` contain the `static_site_id` and the `build_id`, which Nextcloud and publish share; knowing the URL is the access |
| Visitors | `/sites/<scope>/<slug>/` | Feature idea: `<scope>` can be a random id like a password, set per site; knowing the URL is the access, as for the two URLs above |

## Compared

| | Simple | Today | Isolated |
| --- | --- | --- | --- |
| Components | publish, Postgres, workers | publish, Postgres, RabbitMQ, workers | publish, Postgres, RabbitMQ, MinIO, workers, result worker |
| Build workers hold | database password; `builds/` and `sites/` | database and broker password; `builds/` and `sites/` | broker password, credentials for its build's bucket; its local scratch space |
| Writes `sites/` | build worker | build worker | result worker |
| A compromised build worker can | change any entry, read and write the queue, write and delete every site | change any entry, put any job on `q.builds`, write and delete every site | put messages on the queues it can write, change its own build |

In both options and today, a compromised build worker can reach whatever its network allows.

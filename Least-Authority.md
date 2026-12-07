## Introduction
The project at scope extends the Nextcloud App "Collectives". Collectives lets Nextcloud users collect and manage shared knowledge in a markdown wiki like e.g. Notion. Our addition will enable users to easily generate static HTML out of a selectable set of collective (markdown) pages and have the static HTML site served under a custom slug and in the future also subdomain.

* [Introduction - Nextcloud Collectives + Publish Service in a nutshell](https://github.com/nextcloud-publish/publish/wiki/Least-Authority-%E2%80%90-Nextcloud-Collectives---Publish-in-a-Nutshell)
* [Architecture - Isolation vs Simplicity](https://github.com/nextcloud-publish/publish/wiki/Least-Authority-%E2%80%90-Architecture-options)
* [Assets](https://github.com/nextcloud-publish/publish/wiki/Least-Authority-%E2%80%90-Assets)
* [Threat model: build process](https://github.com/nextcloud-publish/publish/wiki/Least-Authority-%E2%80%90-Threat-model-of-the-build-process)
* [Threat model: deployed pages](https://github.com/nextcloud-publish/publish/wiki/Least-Authority-%E2%80%90-Threat-model-of-deployed-pages)

## What do we want to discuss?
* Authentication
  1. How good is our [current authentication model](https://github.com/nextcloud-publish/publish/wiki/Least-Authority-%E2%80%90-Architecture-options#authentication)?

* Hosting
  1. Can the [delivery of deployed HTML](https://github.com/nextcloud-publish/publish/wiki/Least-Authority-%E2%80%90-Threat-model-of-deployed-pages) in its current implementation be considered safe (enough)?
  2. How to communicate [potentially dangerous configurations](https://github.com/nextcloud-publish/publish/wiki/Least-Authority-%E2%80%90-Threat-model-of-deployed-pages#deliver-content-under-same-subdomain) to admins?

## Our goal with this consulting
* **Finalize Architecture:** We need to finalize our architecture before our first release. Here we are in a difficult situation:
Our admin target audience wants/needs a simple service which is maintainable and easy to understand.
On the other side, we ask ourselves [how much isolation](https://github.com/nextcloud-publish/publish/wiki/Least-Authority-%E2%80%90-Architecture-options#compared) we need during building HTML based on user input we don't know
to provide a reasonably secure service.
* **Widen our Security Perspective**: Learn about dangers/problems we don't see yet from our dev perspective


## Project Structure
The project is made up of several repos containing code and documentation for each of the services / components described above

* Our [feature branch](https://github.com/nextcloud/collectives/pull/2769) at [Nextcloud collectives](https://github.com/nextcloud/collectives)
* [Publish API service](https://github.com/nextcloud-publish/publish) ([API reference](https://nextcloud-publish.github.io/publish/))
* [Publish worker service](https://github.com/nextcloud-publish/publish-worker)
* [SSG library](https://github.com/nextcloud-publish/ssg-library) ([security model](https://github.com/nextcloud-publish/ssg-library#security-model))
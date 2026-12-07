---
title: "From a Form to a Running Database on a Talos Lab"
date: 2026-12-07
tags: [platform-engineering, backstage, crossplane, argocd, kubernetes, gitops, homelab]
draft: false
---

## Start here

A golden path is a road someone already paved, so you do not have to hack through the brush at 4 p.m. on a Friday. In my Talos lab it starts with a Backstage template called "New web service". Fill in a name and an owner, click once, and the platform does the tedious parts. A second template, "Add a Postgres database", gives that service a database the same way.

This post walks the whole path: what the form creates, where the one human gate sits, how a database becomes five lines of YAML, and what I would not defend in production.

## The golden path: from a form to a running service

```mermaid
flowchart LR
    A["1. Form<br/>Backstage template"] --> B["2. New repo<br/>app, Dockerfile, CI, deploy/"]
    B --> C["3. CI<br/>image to ghcr, tag sha7<br/>bump newTag [skip ci]"]
    C --> D["4. Lab repo PR<br/>adds Argo Application<br/>a human merges"]
    D --> E["5. Argo CD<br/>syncs namespace and Deployment"]
    style D stroke-width:4px
```

The heavy border is the only step that waits on a person.

![The New web service form in Backstage](/golden-path-backstage-form.jpg)

**The repo.** The scaffolder creates a public repo under my GitHub account with a small app, a Dockerfile, a `deploy/` folder of Kustomize manifests and a CI workflow. Nobody copies a starter repo and renames forty strings. The template does it, and it gets the boring parts right every time.

**The build.** On every push, CI builds the image and pushes it to `ghcr.io` tagged with the first seven characters of the commit SHA. Then it bumps `newTag` in `deploy/kustomization.yaml` and commits that with `[skip ci]` in the message. Without that flag the bump commit would trigger another build, which would bump the tag again, forever. CI talking to itself is not a feature.

**The gate.** The template also opens a pull request against the lab repo that adds the service's Argo CD Application. This is the one step that waits on a human, and it is on purpose. A new service gets a namespace, a sync and a slot in the cluster, which is exactly the kind of change I want a person to look at before it happens. Merge the PR and Argo CD picks it up on its next poll. No kubectl, no cluster credentials handed to the template, and a Git history that explains who approved what.

**The trade.** The image tag lives in Git, not in a registry watcher. That costs one extra commit per build and buys a deploy you can read in `git log` and revert with `git revert`. For a lab, and for plenty of production setups, I will take that trade every time.

Here is the result in Argo CD for a service called `hello-db`: Synced, Healthy, with the app, its database pod and volume, the connection Secret, the HTTPRoute and the dashboard all in one tree.

![The hello-db application tree in Argo CD](/golden-path-argocd-tree.jpg)

## Self-service infrastructure: asking for a database

A team asks for a database in five lines of YAML, and the platform decides everything else. That is the whole pitch for Crossplane in this lab, and it works because the request is an API, not a ticket.

**The API.** A `PostgresDatabase` is a composite resource definition (XRD) in the `platform.lab.internal` group. [Crossplane v2](https://docs.crossplane.io/v2.0/whats-new/) made these namespaced and dropped claims, so the request lives in the app's own namespace, next to the app. The schema is the guardrail:

```yaml
size:
  type: string
  enum: [small, medium]
  default: small
instances:
  type: integer
  minimum: 1
  maximum: 2
  default: 1
```

Nobody can ask for 500Gi, because the field does not exist. That is a review comment you never have to write.

**The request.** This is everything a team commits:

```yaml
apiVersion: platform.lab.internal/v1alpha1
kind: PostgresDatabase
metadata:
  name: hello-db-pg
  annotations:
    argocd.argoproj.io/sync-options: Prune=false
spec:
  size: small
  instances: 1
```

**The composition.** Behind the API, a pipeline runs two functions. `function-go-templating` renders a CloudNativePG `Cluster` from presets (small is 5Gi of storage and 256Mi of memory, medium is 10Gi and 512Mi), and `function-auto-ready` handles readiness. Crossplane v2 can compose any Kubernetes resource, so no provider is installed. The template reads the observed cluster phase and marks the request ready only when CNPG reports "Cluster in healthy state". Storage is NFS, same as the lab's other Postgres. Fine for a lab, not something I would defend in production.

**The result.** From merged PR to a healthy cluster took about 95 seconds in my test. CNPG writes a Secret named `<name>-app` with host, port, username, password, database name and a ready-made connection `uri`, and the app reads it through a `secretKeyRef`.

**The form.** In Backstage, "Add a Postgres database" asks for a service, a size and an instance count, then opens a PR in the lab repo with two new files: the request above and its own Argo CD Application. Merging the PR is the approval. The database gets its own Application on purpose, so removing a service never prunes its data, and `Prune=false` backs that up. Delete the `PostgresDatabase` by hand and the cluster and its volume go with it. I tested that so you do not have to.

## Seeing it

Every service gets a Grafana dashboard from the same template: pods ready, request rate, database query latency, CPU, memory and restarts.

![The hello-db dashboard in Grafana](/golden-path-grafana.jpg)

The first version of that dashboard was wrong in an instructive way. It had been copied from the nginx-based starter, so the request panels queried `nginx_http_requests_total` while the app, now a Python service, exports `hello_db_requests_total`. Every panel that depended on those metrics said "No data" and nothing complained. A dashboard that renders fine and shows nothing is the quietest kind of broken. Test your golden path with the second service, not only the first.

## Guardrails and honest gaps

What keeps this safe to hand to other people:

- **The PR is the gate.** Nothing reaches the cluster without a merge, and the merge is attributable.
- **`Prune=false` on data.** Removing a request from Git does not delete the database.
- **Read-only tokens where possible.** The Backstage integration reads the cluster and does not write to it.
- **Pinned versions.** Charts, functions and images are pinned, so an upstream release cannot change the lab while I sleep.

What I would fix before calling it production:

- **No backups.** The databases live on NFS, which cannot snapshot, and the lab has no object storage yet. Object storage for CNPG backups is next.
- **NFS for Postgres.** Fine for a lab. For anything real I would use block storage.
- **Two sources of truth.** One service keeps its database request in its own repo, while the template puts requests in the lab repo. It works, and it is an inconsistency I should clean up.

## What is next

A `WebService` composite resource that collapses the Deployment, Service, route and dashboard into one request, and a Keycloak client resource so new services get single sign-on on creation. After that, backups.

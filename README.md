# Case study: a contributor platform for a charity auction

**Role:** Software Engineer (Volunteer), sole engineer across the project, 2025 to present
**Stack:** Vue 3, TypeScript, Flask, NocoDB, PostgreSQL, Socket.IO, Docker, Coolify, GitHub Actions
**Code:** public, six repositories in the [Roll4Rights organization](https://github.com/Roll-4-Rights)
**Status:** contributor portal in use; first-party auction platform in pre-launch

> **At a glance:** six public repositories, roughly 480 commits, two Vue front ends, three
> Flask services, one dedicated real-time service, a 17-route portal, a 12-module API, and
> 13 NocoDB tables, designed, built, and operated by one engineer.

## The situation

Roll4Rights runs charity auctions. Contributors, both people and businesses donating items
or experiences, had to get their listings to the team, get them approved, and then stay in
touch about details. That process lived in Google Drive and email. It worked, but it put the
burden on the client's small team: chasing contributors for photos, re-typing item details
into listings, and answering the same questions repeatedly.

The ask was a place where contributors could submit their own items, review how those items
would be listed, edit them after submitting, and communicate with the team, without the team
becoming a help desk.

I designed and built it alone, end to end: the contributor portal, the API layer, the
real-time services, and the team's self-hosted workspace, all deployed on infrastructure I
run.

## Screenshots

<!-- Add images to docs/screenshots/ and uncomment this block:

<div align="center">
  <img src="docs/screenshots/home.png" width="48%" alt="Contributor dashboard" />
  <img src="docs/screenshots/donate-items.png" width="48%" alt="Item submission form" />
</div>

<div align="center">
  <img src="docs/screenshots/forum.png" width="48%" alt="Community forum with live chat" />
  <img src="docs/screenshots/admin.png" width="48%" alt="Admin listing review" />
</div>

-->

## How it works

```mermaid
flowchart LR
  C[Contributors] -->|HTTPS| P[Vue 3 contributor portal]
  P -->|session cookie| F[Flask donate API]
  P <-->|Socket.IO| CH[Chat and forum service]
  F -->|REST with server-side token| N[NocoDB]
  F --> DB[(PostgreSQL)]
  A[Admins] -->|NocoDB GUI| N
  N --> DB
  B[Bidders] -->|HTTPS| AU[Vue 3 auction app]
  AU -->|session cookie| AF[Flask auction API]
  AU <-->|Socket.IO| AS[Auction real-time service]
  AF --> DB
  T[Team] --> NC[Self-hosted Nextcloud]
```

- **Contributor portal** (`r4r-donator-app`, Vue 3, TypeScript, Vite): registration, item
  submission, review and edit of submitted items, contributor-to-contributor chat over
  Socket.IO, direct messaging to the admin team, announcements, an event calendar, and FAQs.
  Seventeen routes, including a five-route nested forum.
- **Donate API** (`r4r-flask-middleware`, Flask, Python): the only path from the browser to
  the data. Holds the NocoDB credential server-side, enforces contributor and admin roles,
  and shapes what the browser receives. Twelve route modules covering auth, donations,
  profiles, content, calendar, uploads, admin, and forum.
- **NocoDB + PostgreSQL**: the admin console. The team reviews submissions there, generates
  listings, sends them to contributors for approval, and publishes announcements and calendar
  entries. Thirteen NocoDB tables.
- **Auction stack** (`r4r-auction-app`, `r4r-auction-flask-middleware`,
  `r4r-auction-socketio`): a first-party auction experience, currently in pre-launch. Bidding
  and winner claims are built and not yet live.
- **Nextcloud**: the team's workspace. Video calls, internal chat, a private calendar, and
  shared files, self-hosted so contributor material never sits in a third-party drive.

Registration is gated by an invitation code the client rotates between campaigns, so only
invited contributors get in. After that, each contributor has their own account and session.

## The repositories

All of the application code is public. Six repositories, roughly 480 commits:

| Repository | What it is | Stack |
| --- | --- | --- |
| [r4r-donator-app](https://github.com/Roll-4-Rights/r4r-donator-app) | Contributor and donor portal: 17 routes, nested forum, item submission, messaging | Vue 3, TypeScript, Vuetify, Tailwind, Vite |
| [r4r-flask-middleware](https://github.com/Roll-4-Rights/r4r-flask-middleware) | Donate API: auth, donations, content, admin, 12 route modules, 13 NocoDB tables | Flask, Python, PostgreSQL, NocoDB |
| [r4r-auction-app](https://github.com/Roll-4-Rights/r4r-auction-app) | Auction front end: bidding, bidder auth, winner claims | Vue 3, TypeScript |
| [r4r-auction-flask-middleware](https://github.com/Roll-4-Rights/r4r-auction-flask-middleware) | Auction API: items, bidder authentication, winner claims | Flask, Python, PostgreSQL |
| [r4r-chat-app](https://github.com/Roll-4-Rights/r4r-chat-app) | Community chat and forum service | Flask, Python, Socket.IO |
| [r4r-auction-socketio](https://github.com/Roll-4-Rights/r4r-auction-socketio) | Real-time auction events | Python, Socket.IO |

## Three problems worth describing

### 1. The browser could see the database

**Symptom:** the first version had the portal calling NocoDB directly. That meant the NocoDB
API token and the table names had to live in client-side code, where anyone who opened the
browser's dev tools could read them. A token plus table names is enough to query the database
directly.

**Change:** I put a Flask API between the portal and NocoDB. The token moved into the server's
environment and never leaves it. The browser now talks only to Flask, which makes the
privileged call itself and returns only the shaped result.

```python
# Illustrative, a generic version of the pattern, not the client's code.

import os
import requests
from flask import Blueprint, jsonify

records = Blueprint("records", __name__)

DATA_API = os.environ["DATA_API_URL"]
DATA_API_TOKEN = os.environ["DATA_API_TOKEN"]  # never sent to the browser


@records.get("/api/records/<record_id>")
def get_record(record_id):
    upstream = requests.get(
        f"{DATA_API}/records/{record_id}",
        headers={"Authorization": f"Bearer {DATA_API_TOKEN}"},
        timeout=5,
    )
    upstream.raise_for_status()
    row = upstream.json()

    # The browser gets a shaped response, not the upstream record.
    return jsonify({"title": row["title"], "status": row["status"]})
```

The browser calls `/api/records/123`. It never learns the upstream URL, the token, or the
table structure behind it.

**Result:** the browser no longer receives credentials or schema. Anyone inspecting network
traffic sees requests to my API, not to the data layer.

**What I'd say about it now:** the original design was not wrong to reuse NocoDB. It was
wrong to let the client be the trusted party. The rule I took away is that any credential
the browser holds is a public credential.

### 2. Group video calls did not work for more than two people

**Symptom:** Nextcloud Talk handled one-to-one calls but would not hold a group call for the
team. The team is small, eight people, and the whole point of the workspace was to stop
paying for and coordinating around a separate video tool.

**Change:** I deployed Nextcloud Talk's high-performance backend as its own container, with
Redis for session state, and configured a TURN relay for participants whose networks block
direct peer connections.

**Result:** eight-person calls, reliably, across different networks and firewalls.

**What each piece does, briefly:** the default call mode is peer-to-peer, which works for
two participants and degrades quickly beyond that. The signaling backend coordinates the
connections instead. TURN exists for the cases where a direct connection cannot be
established at all, usually corporate firewalls and symmetric NAT. Media is relayed through
the server rather than failing.

### 3. Replacing a shared drive with an approval loop

**Symptom:** the old workflow had no state. An item was a folder, an approval was an email,
and nobody could tell which listings were final, which were waiting on the contributor, or
which had been changed after the fact.

**Change:** submissions now enter NocoDB as structured records. The team reviews them,
generates a listing, and sends it back to the contributor to approve or edit. Contributors
can revise their own items after approval. The team sees the current state in one place.

**Result:** the client stopped maintaining a shared drive, and the status of every submission
is visible without asking anyone.

**What I'd do next:** listing generation is still manual inside NocoDB. The obvious next step
is templating it so the team reviews a generated listing instead of assembling one.

## Infrastructure

The platform originally ran on Azure. I migrated it to a single Hetzner VPS running Coolify,
which brought total hosting, every service plus backups, to about **$12/month**. The
migration was partly cost, partly a preference for managing the stack directly.

What that put on me: the reverse proxy, TLS certificates, container orchestration, and
backups for everything including Nextcloud and its Postgres and Redis instances. The two
Flask APIs run CI through GitHub Actions. None of it is exotic, but it is the difference
between using a platform and operating one.

## Outcomes

- Six public repositories and roughly 480 commits across the platform
- About 200 contributor accounts, with hundreds of auction items submitted through the portal
- A nine-person team workspace on self-hosted Nextcloud, including eight-person group calls
- Contributor intake and listing approval used across two auction campaigns. Bidding itself
  ran on Shopify during that period.
- The organization raised roughly $50K across those auctions, organization-wide, not from
  this platform alone
- Hosting reduced to about $12/month for all services and backups
- A first-party auction platform built and currently in pre-launch

## What I'd do differently

- **Per-person invitations instead of a shared code.** A rotating code is fine for a small
  nonprofit, but it can be forwarded. Individual invite links with expiry would be better.
- **Generate listings automatically.** It is the last manual step in an otherwise
  self-service workflow.
- **Build the API layer first.** I added Flask after the exposure problem appeared. It should
  have been the starting architecture.
- **Native auction flow.** Bidding ran on Shopify. A first-party auction experience is built
  and in pre-launch, and it is the natural next chapter.

## What this taught me

The most useful habit I built here was treating every credential the browser can see as
public, and every manual step as a candidate for automation. Most of the improvements above
came from asking "who is trusted with this, and why?" rather than from new technology.

## About the code

The application code is public in the [Roll4Rights organization](https://github.com/Roll-4-Rights):
six repositories covering the Vue front ends, the Flask APIs, the chat service, and the
real-time auction service. This document describes the architecture and the decisions behind
them. It contains no contributor data and no internal hostnames or secrets.

The real implementation of the API-boundary pattern above is in
[`r4r-flask-middleware`](https://github.com/Roll-4-Rights/r4r-flask-middleware). The portal is
[`r4r-donator-app`](https://github.com/Roll-4-Rights/r4r-donator-app).

# PubMed Literature Watch

A self-hosted [n8n](https://n8n.io) workflow that turns a search topic into a clean, de-duplicated table of recent biomedical papers. Send a topic to a webhook and the flow queries PubMed, reshapes the response, and writes the results to PostgreSQL — all running locally in Docker.

It implements a classic automation pattern end to end:

> **Webhook** (receive a topic) → **REST API** (query PubMed) → **Transform** (clean the JSON) → **PostgreSQL** (store the results)

---

## What it does

1. You send a research topic to the webhook (e.g. `?topic=CRISPR`).
2. n8n calls the NCBI PubMed **ESearch** endpoint to find the most recent matching articles and get their PubMed IDs (PMIDs).
3. It calls **ESummary** to turn those IDs into full article summaries.
4. A Code node reshapes PubMed's awkward, ID-keyed response into one clean record per paper.
5. A Postgres node writes each paper to the database using **Insert or Update**, so re-running the flow never creates duplicates.

The result is an idempotent "literature watch" you can point at any gene, drug, or mechanism.

---

## Architecture

```mermaid
flowchart LR
    A[Webhook<br/>GET ?topic=] --> B[HTTP Request<br/>PubMed ESearch]
    B --> C[HTTP Request<br/>PubMed ESummary]
    C --> D[Code node<br/>transform JSON]
    D --> E[(PostgreSQL<br/>papers table)]
```

Two containers, defined in `docker-compose.yml`:

- **n8n** — the workflow engine and editor (published on port `5678`).
- **postgres** — the database that stores the papers (not published to the host; reachable only by n8n over Compose's private network).

---

## Tech stack

- **n8n** (self-hosted, Docker)
- **Docker** + **Docker Compose**
- **PostgreSQL 16**
- **NCBI PubMed E-utilities** (ESearch + ESummary) — free, no API key required

---

## Project structure

```
pubmed-literature-watch/
├── docker-compose.yml                  # the stack: n8n + postgres
├── workflows/
│   └── pubmed-literature-watch.json    # the exported n8n workflow
├── .env.example                        # template for secrets (copy to .env)
├── .gitignore                          # keeps .env out of version control
└── README.md
```

> Adjust the workflow path to wherever you saved the exported JSON.

---

## Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (or Docker Engine + the Compose plugin)

That's it — no Node.js, Postgres, or n8n installation needed; everything runs in containers.

---

## Getting started

### 1. Start the stack

From the project folder:

```bash
docker compose up -d
```

Compose creates a private network, starts Postgres, waits for its healthcheck to pass, then starts n8n. Check it's up:

```bash
docker compose ps
```

### 2. Open n8n

Visit [http://localhost:5678](http://localhost:5678) and create a local owner account (first run only).

### 3. Create the database table

The workflow writes to a `papers` table that needs to exist first. Open a shell into Postgres:

```bash
docker exec -it n8n-postgres psql -U n8n -d literature
```

Then create the table and the unique constraint:

```sql
CREATE TABLE IF NOT EXISTS papers (
  id           SERIAL PRIMARY KEY,
  pmid         TEXT,
  title        TEXT,
  journal      TEXT,
  pubdate      TEXT,
  authors      TEXT,
  url          TEXT,
  retrieved_at TIMESTAMPTZ DEFAULT now()
);

ALTER TABLE papers ADD CONSTRAINT papers_pmid_unique UNIQUE (pmid);
```

Exit with `\q`.

> The `UNIQUE (pmid)` constraint is required, not optional: it's what lets the workflow's **Insert or Update** step detect an existing paper and update it instead of inserting a duplicate.

### 4. Import the workflow

In n8n: **Workflows → ⋮ / Import from File** and select `workflows/pubmed-literature-watch.json`.

### 5. Re-create the Postgres credential

See [Configuration & secrets](#configuration--secrets) below — the imported workflow has the Postgres **node**, but credentials are never included in an export and must be entered once.

### 6. Run it

Publish the workflow, then call the webhook (see [Usage](#usage)).

---

## Usage

The webhook takes the search topic as a query parameter named `topic`.

While building/testing, use the **Test URL** (listens for one event after you click *Listen for test event*):

```
http://localhost:5678/webhook-test/pubmed?topic=CRISPR
```

Once the workflow is **published**, use the always-on **Production URL**:

```
http://localhost:5678/webhook/pubmed?topic=gut+microbiome
```

Swap `topic=` for anything you like — `epigenetics`, `GLP-1`, `mRNA+vaccine`, etc. (spaces become `+` or `%20`). Each call stores the latest matching papers; running the same topic again updates rather than duplicates.

Inspect what landed:

```bash
docker exec -it n8n-postgres psql -U n8n -d literature -c "SELECT pmid, title, journal FROM papers;"
```

---

## Database schema

| Column         | Type          | Description                                         |
| -------------- | ------------- | --------------------------------------------------- |
| `id`           | `SERIAL`      | Auto-incrementing primary key                       |
| `pmid`         | `TEXT`        | PubMed ID (unique — the de-duplication key)         |
| `title`        | `TEXT`        | Article title                                       |
| `journal`      | `TEXT`        | Journal name                                        |
| `pubdate`      | `TEXT`        | Publication date as reported by PubMed              |
| `authors`      | `TEXT`        | Comma-separated author names                        |
| `url`          | `TEXT`        | Direct link to the article on pubmed.ncbi.nlm.nih.gov |
| `retrieved_at` | `TIMESTAMPTZ` | When the row was written (auto-stamped, timezone-aware) |

---

## How it works, node by node

1. **Webhook** — n8n acts as a *server*, waiting for an inbound request. The topic arrives at `{{ $json.query.topic }}`.
2. **HTTP Request → ESearch** — n8n becomes a *client* and calls PubMed's search endpoint with the topic, returning a list of PMIDs (capped with `retmax`, newest first via `sort=date`).
3. **HTTP Request → ESummary** — turns those IDs into full summaries. The ID array is joined into a comma-separated string with `{{ $json.esearchresult.idlist.join(',') }}`.
4. **Code node** — PubMed returns an object *keyed by PMID*; this node loops over `result.uids`, reads each paper via bracket notation (`result[uid]`), and emits one clean, flat record per paper (fanning one input item out into many).
5. **Postgres (Insert or Update)** — writes each record, matching on `pmid` so re-runs stay idempotent.

---

## Idempotency

The combination of a `UNIQUE` constraint on `pmid` (in the database) and the **Insert or Update** operation matching on `pmid` (in n8n) means running the workflow any number of times for the same topic keeps the table stable — existing papers are updated in place, only genuinely new ones are inserted. No duplicates, ever.

---

## Configuration & secrets

### Postgres credential in n8n

An exported n8n workflow contains the **nodes and their settings, but never the credential secrets** — by design, so passwords don't leak through shared JSON. After importing the workflow you must create the Postgres credential once:

1. Open the **Postgres** node → **Credential to connect with → Create New**.
2. Enter:

   | Field    | Value           |
   | -------- | --------------- |
   | Host     | `n8n-postgres`  |
   | Database | `literature`    |
   | User     | `n8n`           |
   | Password | `n8n_pass`      |
   | Port     | `5432`          |
   | SSL      | off / disable   |

3. Save (n8n tests the connection) and make sure the node's table is set to `papers`.

> The host is the **container name** `n8n-postgres`. This resolves because both containers share Compose's private network, where service/container names work as DNS hostnames — no IP addresses needed.

### Keeping the database password out of Git (recommended)

This repo ships with a throwaway local password hard-coded in `docker-compose.yml`, which is fine for a local demo. For anything real, move the secret into a `.env` file that is **not** committed.

**1. Reference the variable in `docker-compose.yml`:**

```yaml
    environment:
      POSTGRES_USER: n8n
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: literature
```

Docker Compose automatically reads a `.env` file in the same folder and substitutes `${POSTGRES_PASSWORD}`.

**2. Create `.env` (your real value, git-ignored):**

```
POSTGRES_PASSWORD=n8n_pass
```

**3. Commit a `.env.example` instead (a template with no real secret):**

```
POSTGRES_PASSWORD=changeme
```

**4. Make sure `.gitignore` excludes the real file:**

```
.env
```

Whatever password ends up in `.env` must match the password saved in the n8n Postgres credential, since both sides need to agree.

---

## Stopping and cleaning up

```bash
docker compose down       # stop and remove containers; volumes (your data) are kept
docker compose down -v    # also delete the volumes — wipes all stored papers and n8n state
```

---

## Notes

- The PubMed E-utilities are free and need no key for light use. NCBI requests no more than ~3 requests/second without a key (≈10/sec with one). This workflow stays well under that.
- `retmax` controls how many papers are pulled per run (default 5 here). PubMed caps a single request at 10,000; beyond that you'd paginate with `retstart`.
- Data persists in named Docker volumes (`n8n_data`, `pg_data`), so it survives container restarts and recreation.

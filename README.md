# Finance AFE Workbench

A capital-expenditure workbench that takes an Authorization for Expenditure (AFE) from request through routing, e-signature, fixed-asset hand-over and capitalisation, with every rule in deterministic code and AI limited to reading documents a person then confirms.

> **About this repository.** Built for a Fortune-500 life-sciences company and running in production there after security review and change-advisory-board (CAB) approval. This public copy is anonymised: the client's name and branding are replaced with "Acme", and every person, customer, product, price, address and identifier in the seed data is synthetic. Credentials and deployment runbooks are removed. Some test fixtures that were exports of real business files were not published, so one check fails (see [Tests](#tests)).

## Outcomes in production

| Metric | Value |
|---|---|
| Users (requesters, coordinators, approvers, fixed-asset accounting, leadership) | 100+ |
| Capital requests processed in Q3 2026 | $25M+ |

## The problem

Capex requests travelled as an Excel template, then a PDF, then a DocuSign envelope, then an email chain. Requesters did not know who had to approve. Approvers sometimes signed a version that had since changed. The Fixed Assets team rebuilt each project by hand in SAP: internal orders, assets under construction (AuC), capitalisation and reconciliation against the budget. Answering an audit question meant searching mailboxes.

The goal was to run the Fixed Assets team's validations once, at the source, so their work shrinks to checking and confirming. SAP stays the system of record.

## What it does

- **Requester-first wizard.** Guides the requester through project, cost centre, budget pot, quotes and justification, and validates each field as it is typed (`blocks`, `warns`, `pending`).
- **Approval routing from the approver matrix.** Derives the full signer chain from a matrix of more than 2,500 rows (division, cost centre, amount thresholds, delegations) and explains why each person is on it. The chain is frozen when the envelope is sent.
- **E-signature.** Renders the AFE form PDF with `pdf-lib` and sends it as a sequential DocuSign envelope through the JWT grant with a service identity. A simulator stands in during development.
- **Fixed-asset hand-over.** On the last signature the app downloads the completed PDF and certificate, compares the actual signers with the frozen routing, and opens the Fixed Assets review. Red flags, matrix drift and SAP keying instructions are derived when read.
- **SAP extracts in, nothing out.** Scheduled SAP report exports (matrix, internal-order budget, order master, PO lines) are posted to an ingest endpoint. The app joins them to AFEs at read time to show budget, commitment and actual per project.
- **Quote reading (optional AI).** Azure AI Document Intelligence proposes values from a vendor quote. A person confirms them before they count. Off by default behind a feature flag.
- **AuC quarterly review and reminders.** Population rules, roll-forward that ties to the general ledger, confirmation packs per reviewer, and scheduled chasers.

## Architecture

```mermaid
flowchart TB
    subgraph Browser["Browser: single-page app, native ES modules, no build step"]
        SC[Screens per persona<br/>requester, coordinator, approver, FA, leadership, admin]
    end
    subgraph API["Express API (server.js)"]
        ID[Identity + roles<br/>Easy Auth headers]
        RT[Routes]
        VW[afeView<br/>one server-side projection]
        DOM[lib/domain<br/>pure functions, no I/O]
        SM[stateMachine<br/>the only lifecycle mutator]
        INT[Integrations<br/>DocuSign, mail, directory, Document Intelligence]
        ING[Ingest<br/>SAP extract parsers, snapshots]
        JOB[Scheduler<br/>in-process jobs, DB lease]
        REPO[Repos<br/>write-through JSONB store]
    end
    PG[(Azure Database for PostgreSQL)]
    DS[DocuSign eSignature]
    SAP[SAP ECC<br/>scheduled report exports]
    DI[Azure AI Document Intelligence<br/>flagged off by default]

    SC -->|fetch /api/*| ID --> RT --> VW --> DOM
    RT --> SM
    RT --> INT
    JOB --> INT & ING
    DOM & INT & JOB --> REPO --> PG
    INT --> DS
    INT -.-> DI
    SAP -->|HTTPS POST + shared secret| ING
```

### Design rules the structure enforces

These rules come from [`docs/architecture.md`](docs/architecture.md) §3.

- **The domain is pure.** `lib/domain/*` takes and returns plain objects. It never touches storage, the network or the clock except through arguments. Every mutation goes `guard → repo write → audit.record → notify.enqueue`.
- **One lifecycle mutator.** `stateMachine.applyTransition()` is the only code that changes an AFE's state. The UI hides buttons; the server enforces.
- **Snapshots, not references.** The routing is frozen when the envelope is sent. A later matrix change never alters an in-flight chain; it raises a red flag instead.
- **Derived at read time.** Validation, red flags, matrix drift, keying sheets, AuC review flags and per-order figures are computed from stored facts when read, so nothing goes stale.
- **Every external system has a simulation mode.** DocuSign, mail, directory lookup and SAP ingest are switched by environment settings, with a labelled stand-in when unconfigured.
- **Master data is edited where the business already edits it.** Each master exports as the workbook it imports from. Imports upsert by key, never delete, and keep the last twenty versions so a bad import is undone by restoring one.

### Key flows

```mermaid
sequenceDiagram
    autonumber
    participant R as Requester
    participant C as Coordinator
    participant API as Express API
    participant DS as DocuSign
    participant FA as Fixed Assets
    R->>API: Draft, validate per field, attach quotes, submit
    C->>API: Preview routing (matrix + rules + SoD exclusions)
    C->>API: Send
    API->>API: Render form PDF, freeze routing snapshot
    API->>DS: Create envelope (sequential signers)
    loop every 10 minutes
        API->>DS: Poll envelope status
    end
    API->>DS: On last signature, fetch completed PDF + certificate
    API->>API: Verify signers against snapshot
    API->>FA: Open FA review with red flags and keying sheet
    FA->>API: Judgement, record internal order (four-eyes on close)
```

## Tech stack

| Layer | Technology |
|---|---|
| Runtime | Node.js 22 LTS, Express 4 |
| Front end | Vanilla JavaScript SPA with native ES modules; no bundler, no build step |
| Data | PostgreSQL (`pg`) as a write-through JSONB store with attachments as `bytea`; in-memory working set; JSON store for local runs |
| Documents | `pdf-lib` and `@pdf-lib/fontkit` for the AFE form and issued packs; an own SpreadsheetML reader and writer on Node's `zlib` (`lib/xlsx`) |
| Integrations | DocuSign eSignature REST v2.1 (JWT grant); SAP report extracts by HTTPS ingest; Microsoft Graph mail (planned) with `.eml` fallback |
| AI | Azure AI Document Intelligence for quote reading, behind the `quoteReading` flag |
| Identity | Entra ID through App Service Easy Auth; managed identity for the database (built, awaiting role grant) |
| Hosting | Azure App Service (Linux), deployed through the company's internal App Service platform as a zip with no `node_modules` |

The production dependency list is four packages: `express`, `pg`, `pdf-lib` and `@pdf-lib/fontkit`.

## The AI boundary

AI in this product reads. It never decides. The full position is in [`docs/architecture.md`](docs/architecture.md) §16. In summary:

| Work | Who does it |
|---|---|
| Rules, routing, thresholds, segregation of duties, drift, reminders, the form, every email body | Deterministic code |
| Reading a vendor quote | Document Intelligence proposes; a person confirms (`quoteReading` flag) |
| Approving, sending back, changing state | A person, always |

Five rules make this safe:

1. **Nothing is accepted silently.** A proposed value is inert until a person accepts it.
2. **A weak read is not offered.** Fields below 80% confidence (`DI_POLICY.minConfidence`) are held back, and the card says so. The 80% is a starting point, not a measured threshold.
3. **Show the source.** Every proposal links to the page and outlines the box it was read from.
4. **Disagreement is shown, never flagged.** An unconfirmed reading appears next to the typed figure as evidence for Fixed Assets. It raises no warning to approvers, because an unconfirmed model output must not reach them.
5. **Provenance travels.** Every figure records whether it was typed, and by whom, or read at what confidence and confirmed by whom.

**Controls.** Document Intelligence is called only from `lib/integrations/docintel.js`, and the boot smoke test fails on an AI client anywhere else. Flags default off, are audited, and `FEATURES_LOCKED` can forbid a flag per environment whatever the admin setting.

**Considered and rejected** (documented in §16):

- LangSmith for tracing, because it would send prompts and document content to a third-party service.
- An autonomous agent that could approve, send back or change state, because a person must decide and the audit must say who.

## Security and compliance

- **No SAP writes.** The tool reads extracts and shows keying instructions. Fixed Assets keys SAP by hand.
- **Signatures are DocuSign's.** The tool stores the completed document and certificate as evidence.
- **Segregation of duties is enforced twice:** when the routing is built (requester, preparer and coordinator are excluded with an audited reason) and again when the envelope is created. The DocuSign sender is a service identity, so nobody holds sender rights over their own AFE.
- **Four-eyes on capitalise and close.** A Fixed Assets checker must confirm the preparer's action.
- **Roles are server-enforced per route and per row.** Seven roles from requester to admin.
- **Machine endpoints** (`/api/ingest/*`, `/api/jobs/tick`) require a shared secret compared in constant time.
- **No secrets in source.** All configuration comes from App Service settings. A pre-upload check greps for GUIDs and hostnames, runs `npm audit` and the smoke suites.
- **Ingest refuses suspicious batches.** Row counts are checked against the batch being replaced, and an import that would empty the approver matrix is rejected.

## Operations

- **Single instance by design.** The in-process scheduler takes a database lease, so a second instance cannot run jobs twice.
- **Recovery.** All state is in PostgreSQL. A new instance restores from it on start-up, behind a readiness gate. DocuSign status re-synchronises by polling after an outage.
- **Measured performance work.** Users are in India, while the app was hosted in West US and the database in East US. After moving both to Central India and cutting round trips, a warm API request went from 225 ms to about 37 ms, and a screen's load event from 2,220 ms to 278 ms. Measuring first showed that nothing was slow; everything was far away and asked too often. Details are in [`docs/architecture.md`](docs/architecture.md) §14.3–14.4.

## Running locally (synthetic data)

```bash
npm install
npm start            # serves on http://localhost:8080 and seeds itself from /seed
```

Without database settings the app uses an in-memory or JSON store, and DocuSign runs in simulated mode. To try the PostgreSQL store, run `docker compose up -d` first.

## Tests

The suite is a set of smoke scripts in `tools/`: rules, routing, envelope, wizard, financials, projects, masters, fixed assets and boot. Some need the local server running (`node tools/run-local.js`).

Result on this public copy: 779 checks passed, 1 failed (a fixture spreadsheet that was not published). The gzip check in the boot script also crashes on Node 24 on the original code.

## Repository tour

| Path | What is there |
|---|---|
| `lib/domain/` | Pure business rules: `afeRules`, `chainBuilder`, `stateMachine`, `redFlags`, `faJudgment`, `reconcile`, `aucReview` |
| `lib/views/` | The single server-side projection every screen reads |
| `lib/integrations/` | DocuSign (live and simulated), Document Intelligence, mail, managed identity |
| `lib/ingest/`, `lib/mdm/`, `lib/xlsx/` | SAP extract parsing and master-data import and export |
| `lib/jobs/`, `lib/scheduler.js` | Envelope polling, outbox drain, reminders |
| `public/` | The SPA |
| `docs/` | PRD, architecture, ERD, system design and the version blueprints |

## My role

I designed and built this application end to end, working with the Fixed Assets and Finance teams through a series of requirement meetings. I built it with Claude Code and Cursor. My work included:

- Turning the Excel-and-email process into a state machine with frozen routing and read-time derivations.
- Designing the AI boundary and taking the application through security review and CAB.
- Diagnosing the latency complaint by measurement and leading the region move.

## License

MIT. See [LICENSE](LICENSE).

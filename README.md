# Agent Link

An AI job-search and application assistant built with React, TypeScript and FastAPI.

Steps 1–4 are implemented: application structure, a live health check, PostgreSQL persistence, registration/login/logout, editable profiles and preferences, private resume files, text extraction, versioned analysis and reviewed profile saving. Resume analysis runs locally by default. An optional Groq adapter is implemented and tested with mocked HTTP responses; live calls have not been verified with a real key. Saved job discovery, Step 6 matching, Step 7 contact research and Step 8 email drafting are implemented; Gmail OAuth/approved sending is implemented with mocked providers, while live provider verification and controlled-recipient delivery remain pending.

## One-click job agent

Start the backend and frontend as usual, sign in, then open **Find jobs**. Upload or select a resume, allow online job/contact research, and select **Start job agent**. No separate worker command is needed: the API starts its PostgreSQL-backed queue consumer automatically. `AUTOMATION_WORKER_ENABLED=false` disables it.

Apply migration `0009_agent_workflows` to existing installations: from `backend`, run `.venv/bin/python -m alembic upgrade head`.

The agent reads the selected resume locally (or reuses its linked reviewed profile), infers target roles unless supplied, searches Google for public company career pages, reads supported public boards and JobPosting JSON-LD, deduplicates results, checks the exact rolling 24-hour window and Delhi/Noida/Gurugram/Gurgaon locations, compares literal resume skills and experience, researches published hiring contacts, and saves up to five versioned email drafts. Automatically extracted qualifications are scoped to the run and **do not overwrite the saved profile**. Review those facts against the attachment before approval.

Google use still requires the owner's authorized SerpApi configuration. This implementation does not read or use keys during installation/tests. Each run's research consent covers bounded public company-page/API reads and up to three additional company-contact Google queries, besides two job-discovery queries. No resume text is sent to Google or an LLM. Career pages are fetched without cookies, authorization headers or inherited proxies, with public-IP validation, pinned TLS connections, redirect checks and response limits. LinkedIn and Naukri are not directly crawled.

The job list separates unknown dates/locations and discovery links; they cannot automatically generate drafts. A date-only publication value cannot establish an exact 24-hour match. No contact is guessed. If a suitable published address cannot be found, the job retains its application link. Coverage is bounded: up to eight discovered career pages and three public boards, ten matching jobs processed and five drafts per run, with four runs per user per hour. This does not promise all available vacancies or guaranteed contacts.

The run is persisted before returning HTTP 202. Browser reload only reads progress; it never restarts research or sends email. Multiple API workers claim distinct rows with PostgreSQL row locks. Queued work survives restart. A running job uses a renewed ten-minute lease; after an interruption, an expired lease becomes a visible failure with saved results preserved, rather than automatically repeating external quota-consuming calls. The user can start a fresh run. The worker never imports Gmail sending or creates approvals. Gmail OAuth, exact-version approval, attachment verification and duplicate-send protection remain separate, explicit actions.

New authenticated endpoints: `GET /api/job-agent/config`, `POST /api/job-agent/runs`, `GET /api/job-agent/runs`, and `GET /api/job-agent/runs/{id}`. Start requests require a selected owned resume, online-research consent and a UUID request key for idempotency. **No run starts merely because the server boots or a resume is uploaded.** The button authorizes that bounded run; recurring schedules are not enabled.

Backend integration and browser tests use synthetic resumes, mocked providers and isolated local database schemas. Live result quality, external source coverage, contact availability and real Gmail delivery still require authorized verification.

## Prerequisites

Step 5B adds **Plan your job search** after sign-in: roles/skills, city/region/country, experience, work mode, optional companies, inclusive posting dates and timezone. Filters persist per user and can be restored from current profile/preferences. Step 5C adds an optional discovery preview through Google MCP and public company-board APIs. LinkedIn and Naukri remain unavailable until permitted search tools are verified.

After updating an existing installation, run `cd backend` then `.venv/bin/python -m alembic upgrade head` to add the saved-filter column. Authenticated endpoints are `GET /api/job-search/config` and `PUT /api/job-search/filters`.

- Node.js 20.19+ on the 20.x line, or 22.12+; Node 24 is supported.
- Python 3.11+ and virtual-environment support.
- PostgreSQL server tools (`initdb`, `pg_ctl`, `psql`, `createdb`). On Debian/Ubuntu these are provided by a PostgreSQL server package; the helper also locates versioned binaries under `/usr/lib/postgresql`.
- Internet access for installing packages.

## Backend setup

Run from the repository root:

```bash
python3 -m venv backend/.venv
backend/.venv/bin/python -m pip install -r backend/requirements-dev.txt
cp backend/.env.example backend/.env
cd backend
.venv/bin/python scripts/local_postgres.py start
.venv/bin/python -m alembic upgrade head
.venv/bin/python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

Backend health: <http://127.0.0.1:8000/api/health>

Interactive API documentation: <http://127.0.0.1:8000/api/docs>

The database helper initializes only `backend/.local/postgres`, disables TCP, and uses OS peer authentication through an owner-only Unix socket on port 55432. It never connects to an existing cluster or reads database password files. The default application configuration points to this new local cluster, so no database credentials are required. The helper is for Linux/macOS development under a regular OS user, not root; it does not configure a production database.

No LLM provider or Gmail account is required. The health endpoint reports application liveness and local mock status; it does not test the database or live external services.

To stop the isolated database later, from `backend`:

```bash
.venv/bin/python scripts/local_postgres.py stop
```

## Frontend setup

In another terminal, from the repository root:

```bash
cd frontend
npm ci
cp .env.example .env
npm run dev
```

Open <http://127.0.0.1:5173>. The dashboard should display **Backend connected** after receiving a successful FastAPI response. If the backend is unavailable, start it and use **Check connection**.

Choose **New here? Create an account**, use a development email and a new password of 12–128 characters, and save your profile and job preferences. Upload a PDF or DOCX of up to 5 MB, select **Analyze resume**, correct the extracted draft and inspect its evidence. Check the replacement acknowledgment and select **Save reviewed profile** to update your profile. Uploading or analyzing alone never replaces your saved details.

## Step 4: resume extraction and review

To create a synthetic sample from the repository root:

```bash
backend/.venv/bin/python backend/scripts/create_sample_resume.py
```

Upload the generated `backend/.local/samples/synthetic-resume.docx` through the app. It contains fictional skills, education, a project and an explicit experience statement. The local section parser extracts those details without contacting an LLM. Local mode leaves employment history and suggested roles empty; these can be entered manually in the review form or extracted with an authorized Groq integration.

Supported processing:

- Text-based PDFs, including a clear failure state for password-protected, malformed or insufficient-text files.
- DOCX paragraphs and tables, including nested tables within configured limits.
- Up to 5 MB per upload, 50 PDF pages, 50,000 extracted characters and 20 MB of uncompressed DOCX contents.
- A separate parsing process with a 25-second wall timeout, 15-second CPU limit and 512 MB address-space limit on supported POSIX platforms. OCR is not implemented.

Processing states are `uploaded`, `processing`, `needs_review`, `completed` and `failed`. Each attempt creates a new analysis version with original extraction evidence. Review corrections are stored separately. Missing facts remain empty; experience duration is extracted only from an explicit years-of-experience statement, never by summing employment dates. Suggested roles are suggestions, not verified qualifications. Quote checks prove that wording occurs in the extracted source, not that qualifications are true.

The app permits one processing attempt per user at a time. Interrupted processing can be retried after a three-minute lease expires. Only the latest analysis awaiting review can be accepted; saving checks the current profile revision to prevent stale writes. Deleting a resume also deletes its stored analysis text and history. Saved profile details remain, with the deleted resume link cleared.

Processing currently completes within the POST request and the UI displays a waiting state. Refreshing retrieves persisted state; durable job queues and live progress streaming remain part of Step 10.

### Optional Groq configuration

Groq is disabled by default. No real credential was accessed or used during implementation. Enable it only after explicit authorization from the credential owner and after checking the selected provider's data-retention terms for resume information.

1. Set `GROQ_CREDENTIAL_USE_AUTHORIZED=true` in backend configuration after authorization.
2. Put `GROQ_API_KEY` in the gitignored `backend/.env`, or supply it through the backend process environment (which takes precedence). Do not put a key in React, source control, chat messages or logs. The adapter loads this specific key only after authorization and per-resume consent; it does not search other files for credentials.
3. Set `GROQ_MODEL` to a model supporting Groq strict structured outputs. The default is `qwen/qwen3.8-27b`; availability, free-tier eligibility and limits depend on the provider/account and must be checked when enabling it.
4. Restart the backend. Select **Groq AI** in the analysis method and explicitly allow that resume's extracted text to be sent to Groq.

The adapter uses a fixed Groq HTTPS endpoint, disables redirects and inherited proxy settings, applies request/output limits and validates its JSON with Pydantic. Unsupported quotes or claims produce a reviewable failure rather than being saved to the candidate profile. Provider errors are sanitized. It does not grant the LLM tools, Gmail access or database credentials. No automatic provider fallback sends personal data to another service.

Authentication uses an opaque HttpOnly, SameSite=Strict cookie. Only its SHA-256 hash is stored in PostgreSQL, and passwords use Argon2id hashes. Sessions expire after 12 hours by default; logout revokes the server-side session. No session token is stored in browser local storage. Application login is independent of Gmail OAuth.

The frontend uses `/api` and Vite proxies it to `http://127.0.0.1:8000`. This also works in `npm run preview`. For a different backend, set the non-secret `API_PROXY_TARGET` in `frontend/.env` and restart Vite. A deployed static frontend will need a reverse proxy for `/api` or an explicitly configured public `VITE_API_BASE_URL` and matching backend CORS settings.

## Verification

From the repository root:

```bash
cd backend
.venv/bin/python scripts/local_postgres.py start
.venv/bin/python -m pytest -q
.venv/bin/python -m alembic check
cd ../frontend
npm run build
```

For a manual integration check, run both development servers, confirm the dashboard connects, stop the backend and press **Check connection** to see the failure state, then restart it and retry.

Account integration tests create and drop a randomly named schema in the isolated local database; they do not clear application accounts or files. They use synthetic accounts and a temporary file-storage directory. Test coverage includes two-user isolation, private download/deletion, session expiry/revocation, cross-origin mutation rejection, validation and persisted authentication limits. Pool disposal and a new client verify that preferences persist across connections and login.

Resume-analysis tests exercise real PDF/DOCX fixtures, table extraction, unreadable/encrypted documents, source-quote validation, explicit acceptance, version history, stale-profile conflicts, deletion cascades, interrupted-run recovery and cross-user access. Groq tests use a mock HTTP transport and a synthetic placeholder key, including malformed-output and provider-failure cases; they do not contact Groq. A separate Chrome walkthrough verified the local upload/analyze/review/save flow and mobile layout.

## Step 3 API

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/api/auth/register` | Create an account and session |
| POST | `/api/auth/login` | Start a fresh session |
| GET | `/api/auth/me` | Read signed-in account identity |
| DELETE | `/api/auth/session` | Revoke the session and clear the cookie |
| GET / PUT | `/api/preferences` | Read or replace your preferences |
| GET | `/api/profile` | Read your candidate profile |
| GET / PATCH | `/api/profiles/{id}` | Read or edit an owned profile |
| GET / POST | `/api/resumes` | List or upload your private resumes |
| GET | `/api/resumes/{id}/download` | Download an owned resume |
| DELETE | `/api/resumes/{id}` | Delete an owned resume and its file |

Additional Step 4 endpoints, all authenticated and scoped to the current user:

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/resume-analysis/config` | Read non-secret provider configuration |
| POST | `/api/resumes/{id}/analyses` | Process a resume locally or with authorized Groq use |
| GET | `/api/resumes/{id}/analyses` | Read the latest 20 analysis versions and their evidence |
| POST | `/api/resumes/{id}/analyses/{analysis_id}/accept` | Save reviewed fields after explicit replacement acknowledgment and a profile revision check |

All mutation requests require `X-Agent-Link: browser`; the frontend supplies it automatically. Browser origins must be in `CORS_ORIGINS`. Unknown or other users' resource IDs return 404 after authentication. Validation errors omit submitted values so passwords are not echoed back. Authentication is limited per email and client IP in 15-minute database-backed buckets.

## Configuration and data boundaries

- Example configuration files contain placeholders only; copying them is optional because local defaults work.
- Real `.env` files, virtual environments, generated files and package caches are excluded from source control.
- `VITE_` variables are public browser configuration and must never contain secrets.
- The health check's LLM, job-source and Gmail entries remain mock status indicators and do not confirm external connectivity. The resume analysis screen separately shows local processing and whether Groq has been enabled. PostgreSQL and document extraction are real local integrations; external job discovery is opt-in and live verification remains pending; Gmail OAuth and approved sending are opt-in and mock-tested; real authorization and controlled-recipient delivery remain pending.
- Resume directories are owner-only and uploaded files use mode 0600. Original filenames are metadata, not storage paths. Database records include checksums and ownership; downloads are served only through authenticated routes.
- The app binds to loopback for development. Before deployment, configure HTTPS, `APP_ENV=production`, `SESSION_COOKIE_SECURE=true`, explicit trusted origins, authorized database access and a private storage location. Non-development environments reject insecure session-cookie configuration. Email verification, password reset and managed production deployment are outside Step 3.
- Never use credentials found in project files without explicit authorization. Start with mocks or placeholders.

## Project documents

- [Implementation workflow](WORKFLOW.md)
- [MVP scope and acceptance criteria](MVP_SCOPE.md)
- [Step 5A source assessment and filter capabilities](JOB_SOURCES.md)

Step 5A selected SerpApi's hosted MCP as the Google Search provider. Its public `tools/list` metadata was checked without a key or search execution. Step 5B filters and the Step 5C discovery clients are implemented. LinkedIn/Naukri permitted job access and authenticated live searches remain unverified.

### Step 5C discovery preview

Search is disabled by default. After explicitly authorizing use of your own SerpApi credential, configure locally (never commit the key):

```dotenv
SERPAPI_CREDENTIAL_USE_AUTHORIZED=true
SERPAPI_API_KEY=YOUR_AUTHORIZED_SERPAPI_KEY
COMPANY_PORTALS_ENABLED=false
```

Restart the backend after changing configuration. Choose Google, confirm the per-run permission checkbox, then select **Search and save results**. This sends the form's confirmed terms to the fixed SerpApi MCP `search` tool and may consume provider quota. The key is loaded only after both permission checks; an environment variable takes precedence over `backend/.env`. No key was read or used during implementation; integration tests use synthetic keys and mocked HTTP responses.

`COMPANY_PORTALS_ENABLED=true` additionally reads up to three discovered Greenhouse, Lever or Ashby boards after you verify the relevant company-board public access/terms. These are direct public read APIs rather than separate MCP servers. Search credentials are never sent to them. Arbitrary careers-page HTML is not fetched.

The preview runs at most two Google searches, reads at most 50 postings per enabled board and permits two runs per user per minute. Responses, network timeouts and query terms are bounded; redirects and inherited proxy authentication are disabled. `POST /api/job-search/preview` requires authentication, the browser request header, filters and `allow_external_search` consent for Google. LinkedIn/Naukri selections report unavailable without external requests.

The original `/api/job-search/preview` endpoint remains available for temporary, unchecked discovery. The interface now uses saved searches described below. An LLM is unnecessary for deterministic retrieval; semantic matching is available through the optional Step 6 Groq adapter.

### Step 5D saved searches and evidence checks

Apply migration `0004_saved_job_searches` with `.venv/bin/python -m alembic upgrade head` from `backend`. Searches save an immutable filter snapshot, source outcomes, normalized jobs and original evidence. Reloading history does not call providers or consume search quota. Each user can access only their own runs and jobs.

- `POST /api/job-search/runs`: consent-protected search and atomic result persistence.
- `GET /api/job-search/runs?offset=0`: latest 20 owned searches.
- `GET /api/job-search/runs/{id}`: saved filters, source outcomes and deduplicated results.
- `GET /api/job-search/jobs/{id}`: owned normalized result and all supporting evidence.

Results are grouped into **confirmed filters**, **needs review** and **excluded**. Date checks require a reliable publication timestamp with timezone. Structured locations, work mode and explicit experience intervals are checked when present; missing facts, remote-country eligibility and conflicting sources remain reviewable. Search snippets cannot prove posting facts. Company names stay unknown when sources supply only a board identifier. Literal role checks are separate from semantic resume matching.

Deduplication is scoped to each run and preserves provenance. It uses namespaced provider IDs and canonical job/application URLs while preserving job-identifying parameters/hash routes; shared generic application pages and distinct provider IDs do not collapse different openings. New runs retain their own snapshots. `first_seen_in_run_at`, source retrieval time, publication, modification and closing timestamps stay separate.

Confirmed filters do not prove that a vacancy is active. Only explicit closure evidence or an elapsed closing timestamp marks a result closed. Existing snapshots are not automatically refreshed. Failed or unavailable searches are retained; execution remains synchronous and a server crash may leave a processing run until background recovery is implemented in Step 10. Live provider verification is still pending.

### Step 5E results dashboard

The saved-results dashboard shows company/role/location/work mode, description completeness, original and application links, publication/update dates and source evidence. Separate groups show confirmed filters, uncertain evidence and excluded mismatches; a confirmed filter is not an active-vacancy or resume-fit claim. Source cards show outcome status and raw record counts alongside deduplicated result counts. A partial-source failure keeps successful results visible.

Use result-group buttons, text search and the source selector to filter saved results locally without consuming search quota. Saved filter snapshots and per-filter explanations remain inspectable. History reload, pagination, loading, empty, processing, failure and retry states are supported. Timestamps use the browser timezone; posting-date filters retain their saved timezone.

To verify the rendered dashboard, start Vite, then in another terminal run `cd frontend && npm run check:results-browser`. Requires Node 22+ and local Chrome (`CHROME_BINARY` can override its path). The check uses a fresh temporary profile and synthetic API responses, tests desktop/390px/320px layouts and writes screenshots under the system temporary directory. It does not sign in to real accounts, access keys or call search providers. The backend's Step 5D tests verify persistent ownership; the browser check verifies presentation and interaction.

To repeat the public metadata check (requires network access, but no credentials), run from the repository root:

```bash
backend/.venv/bin/python backend/scripts/inspect_search_mcp.py
```

The script does not load `.env` or execute search tools. It writes the public tool schemas to `backend/source-research/serpapi-tool-catalog.json`. The separate `backend/job_sources.example.json` describes planned sources with activation disabled; the app does not consume it yet.

## Step 6: resume–job matching and shortlisting

Apply migration `0005_job_matching` from `backend` using `.venv/bin/python -m alembic upgrade head`. In Saved searches, open **Resume fit and match history** on a result and choose **Compare with my profile**. A nonempty saved, reviewed profile is required.

Local mode checks literal skill mentions and explicit experience bounds without contacting providers. Optional **Groq semantic matching** compares skills, responsibilities and requirements not evidenced in your profile. It uses the existing authorized Groq configuration and requires a separate per-comparison checkbox allowing saved profile qualifications and that posting description to be sent. It requires a captured posting description; discovery snippets alone are insufficient. Groq has only been tested with mocked HTTP, not a live key. No credentials were accessed during implementation.

Assessments preserve profile snapshots and revisions. Editing your profile marks older assessments outdated; comparing again adds a new assessment. History reloads do not call Groq. Numerical scores are not used. Supporting quotes establish wording, not the truth of an interpretation; review the original requirements and evidence. Unknown location/experience stays unknown, search exclusions stay visible, and fit does not prove that a vacancy is open.

**Shortlist**, **Dismiss** and **Clear selection** persist per saved job. Use **Filter by selection** to view those choices without rerunning searches. Decisions are independent of matching and never imply an application was sent.

- `GET /api/job-matching/config`: non-secret provider availability.
- `GET / POST /api/job-search/jobs/{id}/matches`: owned history (20 per page, `offset`) or a new assessment (`provider`, `allow_external_processing`).
- `PATCH /api/job-search/jobs/{id}/decision`: `undecided`, `shortlisted` or `dismissed`.

All routes enforce ownership; Groq attempts are limited to three per user per minute. Processing remains synchronous. Backend tests use the isolated passwordless test schema and synthetic providers; `npm run check:results-browser` also covers consent, match evidence, outdated history, selections and mobile layout with synthetic APIs.

## Step 7: published recruiting contact research

Apply migration `0006_contact_research` from `backend` using `.venv/bin/python -m alembic upgrade head`. Open **Recruiting contacts and evidence** on a saved job and select **Research contacts**. By default this checks captured posting content locally, without an LLM, credentials or network requests.

The agent suggests only literal email addresses published alongside hiring language in that selected posting. It saves the address, source URL, supporting excerpt, original capture time and posting association. Unrelated, explicitly unsuitable and common non-reply/support/privacy addresses are omitted. It does not guess or reconstruct addresses, confirm ownership/deliverability, or treat a board identifier as a company name. Review each source before using a recipient; contextual rules are conservative heuristics, not a guarantee of hiring authority.

Optional external sources reuse Step 5 configuration:

- **Public company-board refresh:** requires `COMPANY_PORTALS_ENABLED=true`, permitted board access and per-run consent. Only Greenhouse, Lever and Ashby fixed API hosts are read. Contacts must belong to the selected posting identity; other board vacancies are ignored.
- **Google recruiting-source discovery:** requires authorized SerpApi configuration and per-run consent. One company/title recruiting-source query is allowed per run. Unknown company identity prevents this query. Returned snippets and links remain unverified leads; their pages are not automatically fetched and their addresses are never promoted to suggested recipients.

Arbitrary careers-page HTML is unsupported. The interface reports unavailable/unsupported sources and preserves contacts from successful sources. When no suitable contact is found, use the saved application link (or original posting link). No-contact results apply only to the checked evidence, not to all possible contacts.

Research history is immutable, owned by the job's user and paginated in batches of 20. Reloading history consumes no search quota. Each new external run requires consent and is limited to two attempts per user per minute. Only job/company information is shared; resume/profile information is excluded. No live provider calls or real credentials were used during implementation.

- `GET /api/contact-research/config`: non-secret source availability.
- `GET /api/job-search/jobs/{id}/contact-research?offset=0`: saved owned research history.
- `POST /api/job-search/jobs/{id}/contact-research`: new research with optional `refresh_company_board`, `use_google` and `allow_external_research` booleans.

Verification includes backend extraction/source/ownership/consent/persistence tests and the synthetic Chrome walkthrough (`npm run check:results-browser`). Email drafting is available in Step 8; contact research never sends messages.

## Step 8: application email drafts

Apply migration `0007_email_drafts` from `backend` using `.venv/bin/python -m alembic upgrade head`. On a saved job, open **Application email drafts**, choose a published recipient and resume attachment (or no attachment), then **Generate new email draft**. A captured posting title and nonempty saved profile facts are required; search snippets cannot establish a job for drafting.

Choose a contact from saved research, or enter a published email, HTTPS source URL and an excerpt containing that exact address, then confirm its company/hiring relevance. User-supplied evidence is labeled accordingly and is not independently verified. Search leads cannot be selected as researched contacts. If no suitable contact is available, use the application link. Recipient sources remain visible beside the editor and in saved versions.

Local mode chooses saved profile facts and composes a short plain-text email without network requests. It mentions the role/company when known, selected skills, an explicit overall experience statement, and selected project/education/employment facts. Employment dates never become inferred years. A single known provider posting ID is labeled a posting reference, not a verified requisition number. Captured application instructions are shown separately for review; the user may need to edit the generated subject or body to follow them.

Optional **Groq relevance selection** uses existing authorized Groq configuration and per-generation consent. It receives skills, projects, education, employment titles/companies and the saved posting. It returns only bounded indices selecting original facts; the backend validates those indices and composes the email. It cannot invent prose, recipients, attachment names or qualifications. Account details, recipient addresses, resume files and credentials are excluded from tool arguments. Tests use mocked HTTP and synthetic keys; live Groq drafting remains unverified. Groq generation is limited to three attempts per user per minute.

Edit the recipient, subject, body and attachment, then **Save draft edits**. Every real change creates an immutable version with recipient evidence, profile snapshot/revision, job snapshot, selected facts and an attachment reference including its checksum. Generated text and original facts are reviewable; user edits are flagged as unverified. Header controls are rejected. Each version has a hash of its exact outgoing fields. Saving requires the expected current version, and concurrent/stale saves return a conflict instead of overwriting another edit. Outgoing changes clear any stored approval marker; actual approval and Gmail sending are provided in Step 9, described below.

**Load version history** shows read-only past content, recipients and attachments. The editor always edits the current draft. Reloads consume no provider quota. Profile changes flag older drafts; generate a new draft to use current facts. Deleted/missing attachments remain in history as unavailable and must be replaced or removed before use. Attachment changes do not automatically rewrite manually edited text: review statements such as “attached my resume.”

- `GET /api/job-search/jobs/{id}/drafting-context`: owned contacts from the latest 20 research runs, owned resumes and provider availability.
- `GET / POST /api/job-search/jobs/{id}/drafts`: list current drafts (20 per page with `offset`) or generate a new draft.
- `GET / PATCH /api/drafts/{id}`: read the current draft or append an edited version using `expected_version`.
- `GET /api/drafts/{id}/versions?offset=0`: immutable version history, 20 per page.

Generation accepts `recipient` as either `{research_id, contact_id}` or `{address, source_url, excerpt, confirm_hiring_relevance: true}`, plus optional `resume_id`, `provider` (`local`/`groq`) and `allow_external_processing`. Editing accepts `expected_version`, `recipient`, `subject`, `body` and `resume_id` (null removes an attachment).

All endpoints enforce ownership, including cross-job contact checks and attachment ownership. Backend tests cover exact facts, model-output rejection, persistence, hashes, edits, approval invalidation, concurrent conflicts, deleted attachments and isolation. The synthetic Chrome check also covers consent, generation, editing, history, conflicts, attachments, reload and mobile layout. Drafting does not send an email or record a formal application.

## Step 9: Gmail authorization and approved sending

The implementation is ready for authorized configuration. Follow [Gmail setup and controlled verification](GMAIL_SETUP.md) to create a Google Web application OAuth client, register the callback, configure local secrets, apply migration `0008_gmail_sending` and run a controlled-recipient test. Gmail is disabled by default; no real Google credentials were accessed or used during implementation.

Development callback: `http://127.0.0.1:8000/api/connections/gmail/callback`. Open the frontend at `http://127.0.0.1:5173/`; frontend and callback must share the same browser hostname. OAuth requests only Gmail sending and account-email identity, with state/session binding, PKCE and encrypted backend tokens. Inbox access is not requested. See the setup guide for production URLs, Google configuration, encryption-key handling and callback logging.

In **Gmail connection**, explicitly connect the sending account. On a saved draft, review the exact saved sender, recipient, subject, body, recipient evidence and attachment. Select **Approve saved version**, then **Send approved email** as a separate action. Approval lasts 30 minutes and binds the draft version/hash and verified sender connection. Edits clear approval; stale profiles, changed/deleted attachments, connection changes and expired approvals block sending. Actual attachment bytes are checksum-verified before approval and before sending.

A durable reservation and one-use approval precede the Gmail call. Repeated requests return the saved attempt; concurrent attempts for the same known posting identity are blocked. Sent, pending or uncertain attempts preserve the draft. Definitive rejections are failed; ambiguous responses/timeouts are uncertain and never automatically retried. Interrupted sends become reviewable as uncertain after three minutes. Check Gmail Sent using the displayed message-ID query and explicitly record a checked outcome before another attempt. A confirmed not-sent result requires a new approval before retrying.

The app records Gmail's returned message ID and email-outreach history. Sending does not prove recipient delivery or formal application completion. The latter remains false in send history. A real, authorized OAuth flow and controlled-recipient receipt/attachment verification remain pending; mocks do not complete live acceptance.

Core endpoints: `GET /api/connections/gmail`, `POST /api/connections/gmail/start`, `GET /api/connections/gmail/callback`, `DELETE /api/connections/gmail`, `POST /api/drafts/{id}/approve`, `POST /api/drafts/{id}/send`, `GET /api/drafts/{id}/delivery`, `GET /api/applications?offset=0`, and `POST /api/send-attempts/{id}/reconcile`. The setup guide documents payloads and failure recovery.

Backend tests exercise mocked OAuth, encryption, refresh/revocation, state/session/cookie validation, callback query redaction, exact MIME/attachment content, approval invalidation, sender/attachment/profile changes, concurrency, uncertain outcomes and ownership. The synthetic Chrome check exercises the review/approval/send flow, invalidation, reconciliation, duplicate suppression, disconnect, history and desktop/mobile layouts. No actual emails are sent by these checks.

## Framework references

- [Vite setup and Node requirements](https://vite.dev/guide/)
- [FastAPI first steps](https://fastapi.tiangolo.com/tutorial/first-steps/)
- [SQLAlchemy ORM tutorial](https://docs.sqlalchemy.org/en/20/tutorial/orm_data_manipulation.html)
- [Alembic migrations](https://alembic.sqlalchemy.org/en/latest/tutorial.html)
- [OWASP session management guidance](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
- [PostgreSQL socket and connection permissions](https://www.postgresql.org/docs/18/runtime-config-connection.html)
- [pypdf text extraction and OCR limitations](https://pypdf.readthedocs.io/en/stable/user/extract-text.html)
- [python-docx document API](https://python-docx.readthedocs.io/en/latest/api/document.html)
- [Groq structured output and supported models](https://console.groq.com/docs/structured-outputs)
# agent-link

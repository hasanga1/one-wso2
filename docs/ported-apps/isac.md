# ISAC — functional specification

**Status:** written ahead of the port. Nothing is built yet.

**Source:** `digiops-marketing/agents/wso2-intent-signal-analytics-central` (`frontend/src` for the UI,
`backend/app` for the API). Where they disagree, the backend wins.

**In One WSO2:** an **ISAC** group under Marketing Ops, at `/marketing-ops/isac`, behind the `isac`
preview flag. The backend is ISAC's FastAPI service, unchanged, configured as
`ONE_WSO2_ISAC_BACKEND_URL`. While the flag is off, the existing outbound ISAC link
(`ONE_WSO2_MARKETINGOPS_ISAC_URL`) stays as it is.

---

## 1. Access

ISAC's `GET /users/me` returns `role: "admin" | "user"`. A `user` gets every screen except those
marked admin below. The backend enforces every admin action itself (`require_admin`); the UI only
mirrors it.

The shell (`IsacShell`) runs the gate ladder from `docs/conventions.md`: not configured → resolving →
failed (Retry) → denied → allowed. An `isac` adapter in `components/side-rail/visibilityFold.ts`
decides the rail rows.

| Flag | Backend URL | Result |
|---|---|---|
| off | any | no ISAC rows or routes; the outbound link shows |
| on | unset | rows shown; every page says "not connected"; no requests |
| on | set | `/users/me` decides each row |

---

## 2. Routes

All paths are relative to `/marketing-ops/isac` and built in `isacPaths.ts`. The index redirects to
`/dashboard`. Tabs are routes; list filters and paging live in the query string.

| Rail item | Target | Source page | Access |
|---|---|---|---|
| Dashboard | `/dashboard` | `Dashboard.tsx` | user |
| Ask AI | `/ask`, `/ask/:sessionId` | `Copilot.tsx` | user |
| Companies | `/companies`, `/companies/:companyId` | `Companies.tsx`, `CompanyDetail.tsx` | user |
| Leads | `/leads`, `/leads/:leadId` | `Leads.tsx`, `LeadDetail.tsx` | user |
| Advanced Search | `/advanced-search` | `ProspectSearch.tsx` | user |
| Reo Leads | `/reo-leads` | `ReoLeads.tsx` | user |
| G2 Intelligence | `/g2-intelligence` | `CompetitiveIntelligence.tsx` | user |
| Data Ingestion | `/data-ingestion` | `DataUpload.tsx` | user; clear stuck run, full resync and reset admin |
| Signal Data | `/signal-data/:section` | see below | user |
| Administration | `/admin/:section` | see below | see below |

**Signal Data** and **Administration** each open a section list, as CadO2's Admin does, so the rail
stays at ten items instead of nineteen.

| Section | Target | Source page | Access |
|---|---|---|---|
| SF Accounts | `/signal-data/sf-accounts` | `SfAccounts.tsx` | user |
| Certifications | `/signal-data/certifications` | `Certifications.tsx` | user |
| Pardot Leads | `/signal-data/pardot-leads` | `PardotLeads.tsx` | user |
| Pardot Snapshots | `/signal-data/pardot-snapshots` | `PardotSnapshots.tsx` | user |
| LinkedIn Campaigns | `/signal-data/linkedin-campaigns/:tab` | `LinkedInCampaigns.tsx` | user |
| LinkedIn Stats | `/signal-data/linkedin-stats/:tab` | `LinkedInStats.tsx` | user |
| G2 Signals | `/signal-data/g2-signals/:product` | `G2Signals.tsx` | user |
| Data Management | `/admin/data-management/:tab` | `Administration.tsx` | user; `maintenance` tab admin |
| Company Management | `/admin/company-management` | `CompanyManagement.tsx` | user; delete, merge, reassign alias admin |
| Country Management | `/admin/country-management` | `CountryManagement.tsx` | user |
| Activity Log | `/admin/activity-log` | `ActivityLog.tsx` | admin |

Admin-only routes and tabs redirect a `user` to `/admin/data-management/overview`.

Not ported: `NLQuery.tsx`, `Campaigns.tsx` and `Contacts.tsx` (routed in ISAC but not in its menu),
and `Trends.tsx` and `G2Intent.tsx` (not used).

---

## 3. API

Base: `ONE_WSO2_ISAC_BACKEND_URL`, including `/api/v1` (for example
`https://apis-stg.wso2.com/qgpf/isac-backend/v1.0/api/v1`). Paths below omit `/api/v1`. Calls go
through `@api/http`; URLs are built in `isacServiceUrls` (`src/config/apiConfig.ts`); query keys are
`["isac", <userSub>, …]`. ISAC's CORS does not allow `PATCH`, and no ISAC call uses it.

| Area | Endpoints |
|---|---|
| Identity | `/users/me`, `/users/me/follows` |
| Dashboard | `/dashboard`, `/trends/overview` |
| Companies | `/companies`, `/companies/counts`, `/companies/export`, `/companies/{id}`, `…/profile`, `…/engagement`, `…/follow` |
| Enrichment | `/company-enrichment/*`, `/contact-enrichment/*`, `/lead-enrichment/*` |
| Leads | `/leads/{id}` |
| Salesforce sync | `/crm-sync/accounts`, `/crm-sync/leads/*`, `/crm-sync/{runId}` |
| Advanced Search | `/prospect-search/*` |
| Reo, G2 | `/reo/*`, `/g2/*` |
| Ad audiences | `/ad-audiences/*` |
| Ask AI | `/ask` (server-sent events), `/ask/sessions/*`, `/ask/resolve`, `/ask/account-contacts/discover` |
| Signal Data | `/sf-accounts`, `/certifications`, `/pardot-leads`, `/pardot-snapshots`, `/linkedin/*` |
| Countries | `/countries`, `/countries/{country}/region`, `/countries/region-map`, `/countries/subdivisions` |
| Data Ingestion | `/sync/*`, `/upload/{kind}`, `/data-imports/{id}` |
| Administration | `/admin/stats`, `/admin/stage-alerts/*`, `/enrichment-backfill/*`, `/companies/{id}/aliases`, `…/absorb/{otherId}`, `/companies/reassign-alias`, `/activity-logs/*` |

Long-running jobs return a run id and are polled with a TanStack Query `refetchInterval`. CSV exports
and the Ask AI stream use `fetchWithReauth`. Salesforce links use `ONE_WSO2_SALESFORCE_BASE_URL`.

---

## 4. Prerequisites outside one-wso2

No ISAC code changes. Done in ISAC's Choreo environment:

1. Subscribe one-wso2's application to the ISAC API, with "Pass Security Context to Backend" on.
2. Add one-wso2's origins to ISAC's `CORS_ORIGINS`.
3. On staging, confirm an ISAC admin signed in to one-wso2 gets `role: "admin"` from `GET /users/me`.

---

## 5. Differences from ISAC

- one-wso2's shell owns the header, rail, sign-in, sign-out and theme. ISAC's `POST /users/logout` and
  `X-ID-Token` header are dropped.
- `@api/http` and TanStack Query replace ISAC's `useApiClient` and `useEffect` fetches. Errors use
  `describeError`; 4xx and mutations are not retried.
- Admin-only screens are gated at the route (§2). Merge and reassign alias are shown only to admins,
  matching the backend.
- Actions that spend credits, write to Salesforce or change data in bulk confirm first.
- Oxygen UI 0.25, `@wso2/oxygen-ui-icons-react` and recharts 3. No new dependencies.

---

## 6. Phases

| # | Phase | Lands |
|---|---|---|
| 1 | Foundations | flag, config key, registry entry and rail adapter, `isacPaths`, `IsacShell`, placeholder routes with gate tests, data layer |
| 2 | Signal Data | section-list frame, seven sections, shared table kit |
| 3 | Core | Dashboard, Companies, Leads, their detail pages, Advanced Search, Reo Leads |
| 4 | Insight | G2 Intelligence, Ask AI |
| 5 | Operations | Data Ingestion, Administration sections |
| 6 | Release | UAT on staging, flag on in production, then remove the flag and the outbound link |

Phase 5 starts real syncs and writes, so it is tested against a local ISAC backend until UAT.

---

## 7. Risks

- ISAC admits any caller with a valid gateway token as `user`. Once one-wso2 is subscribed, access is
  no longer limited to those who can sign in to ISAC's own application.
- Companies, Leads and Advanced Search are wide tables; check them beside the rail at laptop widths.
- An id in `ISAC_ITEM_IDS` with no case in the rail adapter is hidden from everyone.

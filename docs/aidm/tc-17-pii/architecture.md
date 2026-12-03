# Architecture / Solution Design

> _AI-generated via LiteLLM (architecture.md) — **unverified** until approved._

## 1. Executive Summary and Architecture Drivers

The Customer Profile page (ticket ADO-5310, release 2.10.0) is added to the existing `profile-web` React workspace as `src/pages/CustomerProfile.js` (BR-013). It talks to the bank's backend customer API. The design adds no new deployable beyond that API and its existing transactional store.

The backend customer API is the single enforcement point for authorization, masking, validation, audit and the success-metric logs. `profile-web` only presents data and hides or disables the edit control.

**Evidence conventions.** FDS facts carry [TC17_fds_customer_profile.md]. Facts from approved discovery answers carry no label and are marked "Discovery". The approved PRD is the upstream artifact. `Assumption:` and `TBD:` mark gaps.

**Version resolution.** No documentation tool result was available for this document, so no library, framework or runtime version could be confirmed. None is stated. The FDS runtime field is unreadable ("[PII_PERSON_4184b05501d55cf575fab6c5c07dbe82] 20"), so the runtime version is TBD. The versions to pin, and their support dates, must be resolved before implementation starts.

### Architecture drivers

| Driver | Source | Architectural consequence |
| --- | --- | --- |
| Data protection outranks speed (BR-011, NFR-003) | Discovery | Masking, authorization and audit are enforced server-side. Audit failure rejects the save. |
| Every update audited, 100% (FR-2106, NFR-005) | FDS, Discovery | The e-mail update and the audit entry are written in one database transaction. |
| Profile load p95 ≤ 2 s on staging under normal branch load (FR-2104, NFR-001) | FDS, Discovery | One read endpoint, no fan-out, and a staging performance test as the gate. |
| TIN and account number never exposed (FR-2107, NFR-006) | FDS | The API response contract excludes them, so they never reach the browser. The UI is not the only defence. |
| WCAG 2.1 Level AA, keyboard-only (FR-2108, NFR-002) | Discovery, FDS | Accessibility is an acceptance gate on the page. |
| Data Privacy Act of 2012 and internal information security policy (BR-016, NFR-004) | Discovery | PII-free logs, least-privilege access and an auditable change trail. |
| Controlled rollout (FR-2110, BR-014) | Discovery | A feature flag moves from a pilot group of branches to all branches. |
| Success metric from server-side logs (FR-2111, BR-015) | Discovery | Structured API request logs for profile load and e-mail save. |

## 2. Constraints and Assumptions

| ID | Constraint / assumption | Source |
| --- | --- | --- |
| C-1 | `profile-web` is a React app built with Babel. Settings are in `babel.config.js`, `jest.config.js` and `.eslintrc.js`. | [TC17_fds_customer_profile.md] |
| C-2 | Do not change `package.json` scripts (BR-012, NFR-007). | [TC17_fds_customer_profile.md] |
| C-3 | The root component is `function App()` in `src/App.js`. The page is `src/pages/CustomerProfile.js`. The API client is `src/api/client.js`. Local mock data is `data/seed.json`. | [TC17_fds_customer_profile.md] |
| C-4 | The local API is `http://localhost:8080`. The staging host is `[PII_IP_ADDRESS_3db8dee4342ebcf949868b4cf5430f48]`. | [TC17_fds_customer_profile.md] |
| C-5 | Release 2.10.0. The planned date is not readable in the source ("[PII_PHONE_8956c9895fe07613d9fa4a488cde73aa]:30"), so the release date is TBD (OQ-3). | [TC17_fds_customer_profile.md] |
| C-6 | Only the e-mail address is editable (BR-009). | Discovery |
| C-7 | Edit authorization comes from a role claim in the bank's existing identity provider token, validated by the API. | Discovery |
| A-1 | Assumption: the backend customer API is an existing service with its own repository and a transactional relational store. The audit table lives in that store, so a single local transaction covers both writes. | Derived from "same transaction" (Discovery) |
| A-2 | Assumption: `customerId` is an opaque identifier containing no personal data, so it can appear in logs. | n/a |
| A-3 | Assumption: the identity provider token carries a stable officer identifier claim. The API uses it as the audit officer id. The claim names are TBD. | n/a |
| A-4 | Assumption: the staging environment mirrors production topology closely enough for the p95 gate. | n/a |
| T-1 | TBD: hosting, deployment targets, availability target, backup and disaster recovery (known gaps). | n/a |
| T-2 | TBD: audit retention and storage policy (OQ-7). | n/a |
| T-3 | TBD: feature-flag mechanism (OQ-8 covers the pilot list). | n/a |

**Contradictions resolved in favour of the newer upstream input.**
- The PRD describes "page analytics" for the handling-time metric (FR-2111). The approved discovery answer derives it server-side from API request logs, and the discovery answer governs. No client-side analytics SDK is introduced.
- The PRD lists the accessibility standard, the percentile and the authorization source as TBD (OQ-4, OQ-5, FR-2104 notes). Discovery now defines them: WCAG 2.1 AA, p95 on staging, and a role claim.

## 3. System Context

```mermaid
flowchart LR
  Officer[Branch officer browser]
  Web[profile-web React app]
  API[Backend customer API]
  DB[(Customer + audit store)]
  IdP[Bank identity provider]
  Logs[API request logs]
  Flag[Feature flag]

  Officer --> Web
  Web -->|GET profile / save e-mail with token| API
  Web -. flag check .-> Flag
  Officer -->|authenticates| IdP
  API -->|validate token and role claim| IdP
  API -->|read; update + audit in one transaction| DB
  API --> Logs
```

| Actor / system | Interaction |
| --- | --- |
| Branch officer | Views profiles. An authorized officer also edits the e-mail. |
| profile-web | Presentation only. Hides or disables the edit control for non-authorized officers. |
| Backend customer API | Owns the profile read, the e-mail update, authorization, masking, validation, audit and request logging. |
| Identity provider (existing) | Issues the token. The API validates it and reads the role claim. |
| Customer + audit store | Holds the customer record and the audit entries. |
| Feature flag | Controls page availability by branch group. The mechanism is TBD (T-3). |
| Branch service lead (Rodrigo Pascual Ilagan) | Escalation contact. E-mail [PII_EMAIL_c1b6043d2608232b02bc9fccbd22fd53], phone [PII_PHONE_80ea1bf0aba706e8b04a82cc1d97306d]. |

## 4. Architecture Decisions

| ID | Decision | Rationale | Alternatives considered | Consequences |
| --- | --- | --- | --- | --- |
| AD-01 | The backend customer API owns the e-mail update and writes the audit entry in the same transaction (Discovery). | Guarantees FR-2106 and NFR-005: no committed update lacks an audit entry. | Client writes audit separately. Asynchronous audit via queue. Both can leave unaudited updates. | The audit table must be in the same transactional store. Audit throughput is bound to the DB. |
| AD-02 | If the audit entry cannot be written, the transaction rolls back, the save is rejected and an error is shown (Discovery). | Data protection outranks speed (BR-011). | Save and retry the audit later. This allows unaudited updates. | Audit store outage blocks e-mail edits (not views). The UI needs an error state. Message text is TBD. |
| AD-03 | The backend API enforces edit authorization. profile-web only hides or disables the edit control (Discovery). | UI checks are bypassable. FR-2109, BR-010. | UI-only enforcement. A separate gateway policy engine, which is over-designed for the scale. | Every save request is authorized server-side. UI hiding is a usability aid, not a control. |
| AD-04 | Authorization is a role claim in the identity provider token, validated by the API (Discovery). | Reuses the bank's existing IdP. No new user store. | A local permissions table. An IdP user-info call per request, which adds latency against the 2 s target. | The claim and role names must be agreed (TBD, OQ-5). Role changes take effect at token refresh. |
| AD-05 | The API masks the mobile number (`•••• 0388` pattern) and never returns TIN or account number. | The full mobile, TIN and account number never reach the browser, network trace or browser memory. FR-2102, FR-2107, BR-001, BR-006. | Masking in the UI only. This exposes full values in the response. | The response contract is the control. The contract test asserts forbidden fields are absent. |
| AD-06 | The load-to-save metric is derived server-side from API request logs for profile load and e-mail save (Discovery). | No client analytics component. The logs are PII-free by design. FR-2111, BR-015. | A client analytics SDK. Not chosen: it adds a PII-handling third component. | Metric accuracy depends on log correlation by officer id and `customerId`. Log retention must cover the baseline period. |
| AD-07 | The 2 s target is p95 of loads on staging under normal branch load (Discovery). | Defines the NFR-001 measurement. | Average or maximum load time. Production-only measurement. | A staging load test is a release gate. "Normal branch load" is TBD and must be quantified. |
| AD-08 | Extend the single existing React workspace and API. No new service, queue or cache. | The scale is branch officers, one read and one write endpoint. Simplest design meeting the stated needs. | A BFF layer. A separate audit microservice. Both add hops against the latency and transaction constraints. | Fewer moving parts. Re-evaluate if load assumptions change. |
| AD-09 | Use a feature flag with pilot-then-all rollout (Discovery). The flag gates page availability in `profile-web`. The API endpoints remain authorized independently of the flag. | FR-2110, BR-014. Rollback is switching the flag off. | A big-bang release. Branch-specific builds. | The flag mechanism is TBD (T-3). It must support per-branch-group evaluation. |
| AD-10 | Test accessibility against WCAG 2.1 Level AA (Discovery). | Makes FR-2108 and NFR-002 testable. | An unspecified "team checks". | Automated and manual keyboard-only checks are in the definition of done. |
| AD-11 | Audit entries store only officer id, field name and time. Assumption: old and new e-mail values are not stored. | FR-2106 states exactly these three items. This also minimizes PII in the audit store. | Storing before and after values. This is more forensic but adds PII and was not requested. | Reconstructing a change is not possible from audit alone. Revisit with compliance (TBD). |
| AD-12 | Library and runtime versions are not selected here. | The versions could not be confirmed. The FDS runtime is unreadable. | Stating versions from memory. Rejected. | Resolve the current supported versions before the first implementation task. |

## 5. Component Design and Responsibilities

```mermaid
flowchart TB
  subgraph profile-web
    App[App.js root]
    Page[pages/CustomerProfile.js]
    Client[api/client.js]
    Seed[data/seed.json local mock]
  end
  subgraph customer-api
    AuthN[Token validation + role check]
    ProfileRead[Profile read handler]
    EmailUpdate[E-mail update handler]
    AuditWriter[Audit writer same transaction]
    ReqLog[Structured request logging]
  end
  DB[(Store: customer + audit)]
  App --> Page --> Client
  Client --> AuthN
  AuthN --> ProfileRead
  AuthN --> EmailUpdate
  EmailUpdate --> AuditWriter
  ProfileRead --> DB
  EmailUpdate --> DB
  AuditWriter --> DB
  ProfileRead --> ReqLog
  EmailUpdate --> ReqLog
```

| Component | Responsibility | Key rules |
| --- | --- | --- |
| `CustomerProfile` page (profile-web) | Renders name, masked mobile, e-mail, home address. Provides the e-mail edit form for authorized officers. Shows the load-failure state with a Retry button. Counts consecutive failed loads in memory for the escalation guidance. | FR-2101, 2103, 2105, 2108, 2112. Name, mobile and home address are read-only (BR-009). Never renders TIN or account number, including error states (BR-006). Does not write PII to console or storage. |
| `App` (`src/App.js`) | Root component. Mounts the page behind the feature flag. | BR-013, FR-2110. |
| API client (`src/api/client.js`) | Attaches the IdP token and calls the profile read and e-mail update endpoints. | Error responses are mapped to UI states without echoing raw bodies. |
| Seed data (`data/seed.json`) | Mock data for local runs. | Must contain no real or TIN-like or account-like values. Reviewed for them (R-6). |
| Token validation and role check (customer-api) | Validates the IdP token and extracts the officer id and role claim. Any authenticated branch officer may read. Only an authorized role may update. | FR-2109, BR-010, AD-03, AD-04. |
| Profile read handler | Returns the four display fields, with the mobile masked. | FR-2104, FR-2107, AD-05. |
| E-mail update handler | Validates the e-mail, then updates the e-mail and writes the audit entry in one transaction. | FR-2103, FR-2106, AD-01, AD-02. Rejects any other field (BR-009). |
| Audit writer | Inserts an audit entry (officer id, field name, time). | A failure aborts the transaction. |
| Request logging | Emits structured logs for profile load and e-mail save, including officer id, `customerId`, endpoint, status, duration and timestamp. | FR-2111. Never logs e-mail, mobile, name, address, TIN or account number. |
| Feature flag | Gates availability by branch group. | FR-2110. Mechanism TBD. |

**Failed-load escalation (FR-2112, Could, BR-008).** After three consecutive failed loads the page may show escalation guidance. This design treats the procedure as manual by default, and the counter is in-memory UI state only. Whether the system enforces it is open (OQ-10). The contact details come from configuration, not hard-coded literals in source.

## 6. Data Architecture

| Data | Fields | Location | Handling |
| --- | --- | --- | --- |
| Customer profile (read) | Name, mobile, e-mail, home address | Customer store, returned by `GET /api/v1/customers/{customerId}` | Mobile masked server-side (BR-001). Nothing persisted client-side. |
| Excluded data | TIN, account number | May exist in the customer store | Never selected into the profile response (FR-2107, NFR-006). Excluded from UI, logs and fixtures. |
| Audit entry | Officer id, field name, time | Audit table in the same store as the customer record (A-1) | Written in the same transaction as the update (AD-01). Retention and access: TBD (OQ-7). |
| Request log record | Officer id, `customerId`, endpoint, status, duration, timestamp | API log pipeline | PII-free. Used for the p95 check and the median load-to-save metric (AD-06). Retention: TBD. |

**Audit entry shape (proposed).** `officer_id`, `field_name` (value `email` in this release) and `occurred_at` (server clock, UTC). Assumption: an `id` primary key is added. The table is append-only for the application role (no update or delete grants).

**Metric derivation (G-1, BR-015).** For each officer and `customerId`, take the time between a profile-load log record and the next successful e-mail-save record. The baseline is captured before the pilot. No numeric target exists yet (OQ-2).

## 7. API, Event, and Integration Contracts

| Contract | Detail | Status |
| --- | --- | --- |
| Read profile | `GET /api/v1/customers/{customerId}`. Requires a valid token. Returns name, masked mobile, e-mail, home address. Never returns TIN or account number. | Path confirmed [TC17_fds_customer_profile.md]. The response schema is proposed. |
| Update e-mail | Assumption: `PUT /api/v1/customers/{customerId}/email` with body `{ "email": "<value>" }`. | TBD: endpoint and payload not specified (OQ-9). |
| Authorization | Bearer token from the bank's identity provider. The API validates signature, expiry, issuer and audience, then checks the role claim. Claim and role names TBD. | Discovery. Details TBD (OQ-5). |
| Feature flag | A flag evaluated in profile-web per branch group. | Mechanism TBD (T-3). |

**Status handling (proposed).**

| Case | API response | UI behaviour |
| --- | --- | --- |
| Success | 200 | Shows the data (read) or the saved e-mail (update). |
| Load failure | Any non-2xx or timeout | Shows exactly "Profile could not be loaded. Try again." with a Retry button (FR-2105, BR-004). |
| Not authenticated | 401 | Redirect to IdP sign-in. |
| Not authorized to edit | 403 | The control is already hidden or disabled. If reached, a generic error. Message text TBD (OQ-5). |
| Invalid e-mail | 422 | Inline validation error. The rules and text are TBD (OQ-6, BR-002). Nothing is saved. |
| Audit write failure | 5xx, transaction rolled back | The save is rejected and an error is shown. No update is persisted (AD-02). Message text TBD. |

Error bodies must not contain personal data. No events or queues are used in this release.

## 8. Deployment Topology and Environments

| Environment | Detail |
| --- | --- |
| Local | `profile-web` against the API on `http://localhost:8080`, or mock data from `data/seed.json`. |
| Staging | Host `[PII_IP_ADDRESS_3db8dee4342ebcf949868b4cf5430f48]`. The p95 load gate and the WCAG checks run here (AD-07). |
| Production | Gated by the feature flag (pilot, then all branches). |

Hosting platform, container or VM targets, and the CI/CD pipeline are not stated in the sources and are TBD (T-1). This design adds no new deployable unit. `profile-web` ships in its existing delivery path and customer-api in its own.

## 9. Security, Privacy, and Threat Considerations

| Threat | Control | Requirement |
| --- | --- | --- |
| Non-authorized officer edits e-mail by calling the API directly | The API checks the validated role claim on every update. The UI hiding is advisory only. | FR-2109, BR-010 |
| Forged or expired token | The API validates signature, expiry, issuer and audience. Rejected requests get 401. | FR-2109 |
| Exposure of the full mobile number, TIN or account number | Server-side masking. TIN and account number are excluded from the response contract. Contract and UI tests assert absence, including error states. | FR-2102, FR-2107, NFR-006 |
| PII leaking into logs, analytics, console, fixtures or error messages | A log schema without personal fields. Review of `data/seed.json` and test fixtures. No raw response bodies are logged. | R-6, BR-016 |
| Unaudited update | Same-transaction audit. Reject on audit failure. The audit table is append-only for the application role. | FR-2106, NFR-005 |
| Audit tampering | Least-privilege DB grants. Retention and access policy TBD (OQ-7). | NFR-004 |
| Invalid or malicious e-mail input | Server-side validation. Parameterized queries. Output encoding by React. | FR-2103, BR-002 |
| Cross-site request abuse | Bearer token in the Authorization header, not an ambient cookie. Assumption: this holds for the existing IdP integration. | n/a |

**Compliance.** The Data Privacy Act of 2012 and the internal information security policy apply (BR-016, NFR-004). Assumption: a compliance review occurs before release (NFR-004). Data classification handling, transport encryption and encryption at rest follow existing bank standards (TBD, not stated in sources).

The synthetic FDS contains TIN, account and personal values. They must not be copied into code, tests or documentation.

## 10. Scalability, Reliability, and Performance

- **Load target.** p95 of profile loads ≤ 2 s on staging under normal branch load (FR-2104, NFR-001, BR-003). "Normal branch load" (concurrent officers and request rate) is TBD and must be quantified before the test is written.
- **Read path.** One handler, one customer query by key, no downstream calls except token validation. Assumption: IdP signing keys are cached so there is no per-request IdP call.
- **Write path.** A single local transaction covering the e-mail update and the audit insert.
- **Scaling.** The expected user base is branch officers, so no caching or horizontal-scale design is introduced. Scaling follows the existing customer-api deployment.
- **Failure behaviour.**
  - A load failure shows the Retry state (FR-2105).
  - An audit-store failure rejects saves but does not affect reads (AD-02).
  - No automatic client retry loops on saves, to avoid duplicate submits. Assumption: updates are idempotent, since the same e-mail set twice yields the same state. Each attempt may still produce an audit entry.
- **Availability, backup and disaster recovery targets.** TBD (T-1). Backup of the audit table follows the customer store's existing backup policy.

## 11. Observability and Operations

| Concern | Design |
| --- | --- |
| Request logs | Structured, PII-free logs for profile load and e-mail save. These are the source for the p95 check and the median load-to-save metric (FR-2111, AD-06). |
| Latency | The p95 of the profile read endpoint is computed from the log duration field. |
| Errors | Count of 5xx, 401, 403 and 422 per endpoint. Audit-write failures are logged as a distinct error code. |
| Failed loads | Assumption: failed-load responses are visible in the API logs. UI-side consecutive failures are not reported. This supports the manual escalation (OQ-10). |
| Rollout segmentation | Assumption: the branch or flag group can be derived from the officer id or token claims. TBD: confirm the approach. |
| Alerting and dashboards | TBD (not stated in sources). A suggested minimum: alert on the audit-write failure rate and on p95 above 2 s. |
| Escalation | After three consecutive failed loads, the officer escalates to the branch service lead (BR-008). Contacts are in section 3. |
| Operating the flag | Pilot branches on first, then all. Turning the flag off removes the page without redeploying. |

## 12. Testing Strategy

| Level | Scope | Requirements |
| --- | --- | --- |
| Unit (Jest, existing config) | Page rendering of the four fields. Edit control hidden or disabled without edit rights. Exact load-failure message and the Retry behaviour. Consecutive-failure counter. | FR-2101, 2103, 2105, 2109, 2112 |
| API unit/integration | Masking pattern `•••• 0388`. The profile response never contains TIN or account number. Role-claim enforcement (401 and 403). E-mail validation rejects invalid values. Only the e-mail field is updatable. | FR-2102, 2103, 2107, 2109, BR-009 |
| Transaction and fault injection | The update and audit entry commit together. A forced audit-insert failure rolls back the e-mail change, and the save is rejected with an error. | FR-2106, NFR-005, AD-02 |
| Contract | Response schema for the read endpoint and the update endpoint (once the endpoint is confirmed, OQ-9). | FR-2104, FR-2107 |
| Security / PII leak | Scan UI states, API logs, fixtures and `data/seed.json` for TIN, account and full mobile values. | FR-2107, NFR-006, R-6 |
| Accessibility | Keyboard-only walkthrough of all page functions. An automated WCAG 2.1 Level AA check (tool TBD, version unconfirmed). | FR-2108, NFR-002, AD-10 |
| Performance | A load test on staging under normal branch load. Pass condition: p95 ≤ 2 s. | FR-2104, NFR-001, AD-07 |
| Metric | Verify the load and save log records can be correlated to compute the median, using staging data. | FR-2111, BR-015 |
| Build integrity | `package.json` scripts are unchanged in the diff. | BR-012, NFR-007 |
| Rollout | Verify the page is unavailable with the flag off, and available for the pilot group when on. | FR-2110, BR-014 |

## 13. Delivery, Migration, and Rollback Strategy

1. Resolve the library and runtime versions (AD-12), the update endpoint (OQ-9) and the flag mechanism (T-3).
2. Implement customer-api changes: role check, masked profile response, e-mail update with the transactional audit, and the request log fields.
3. Implement the `CustomerProfile` page, wired to `src/api/client.js` and mounted in `App`.
4. Run the staging gates: p95, WCAG 2.1 AA, PII-leak scan, fault-injection test.
5. Capture the handling-time baseline before the pilot (R-1).
6. Enable the flag for the pilot branches (list TBD, OQ-8), then for all branches.

**Migration.** No data migration or legacy coexistence is stated in the sources. The only schema change is an additive audit table, if one does not already exist (A-1). Any existing audit table and its fit for FR-2106 are TBD.

**Rollback.**
- Turn the feature flag off to remove the page for all or some branches.
- The API changes are additive. The update endpoint is not reachable from the UI when the flag is off, but it stays protected by the role check.
- Rolling back the audit table is not advised once entries exist, to avoid losing audit data.

## 14. Risks and Technical Debt

| ID | Risk / debt | Mitigation | Link |
| --- | --- | --- | --- |
| TR-1 | Audit-store outage blocks e-mail saves (AD-02). | The trade-off is intentional. Alert on the audit failure rate. | R-5 |
| TR-2 | No numeric handling-time target or baseline. | Capture the baseline before the pilot. | R-1, OQ-2 |
| TR-3 | The role claim and role names are undefined. | Agree with the identity provider and security owners. | R-3, OQ-5 |
| TR-4 | The update endpoint, payload and validation rules are unspecified. | Resolve before the contract tests. | R-4, OQ-6, OQ-9 |
| TR-5 | Audit retention and storage policy are open. | Agree with compliance. | OQ-7 |
| TR-6 | "Normal branch load" is undefined, so the p95 gate could be disputed. | Quantify with operations. | NFR-001 |
| TR-7 | The runtime and library versions are unconfirmed. | Resolve before work starts (AD-12). | n/a |
| TR-8 | Hosting, availability, backup and disaster recovery are undefined. | Capture in a follow-up with platform owners. | T-1 |
| TR-9 | The feature-flag mechanism is unresolved. | Choose an existing bank capability if available (TBD). | T-3 |
| TR-10 | The FDS sensitive values could leak into fixtures or logs. | PII scan in the CI and test suites. | R-6 |
| TR-11 | The release date is unreadable. | Confirm with release management. | R-8, OQ-3 |
| TR-12 | The audit record omits old and new values (AD-11). | Revisit with compliance. | n/a |

## 15. Requirement-to-Component Traceability

| Requirement | Components | Design notes and acceptance |
| --- | --- | --- |
| FR-2101 | Page, profile read handler | Shows name, mobile, e-mail, home address. Name, mobile and home address are read-only (BR-009). |
| FR-2102 | Profile read handler, page | Mobile masked server-side as `•••• 0388`: only the last four digits (BR-001). |
| FR-2103 | Page, e-mail update handler | The e-mail is validated server-side before saving (BR-002). Invalid values are not saved. The rules and error text are TBD (OQ-6). Only the e-mail is editable. |
| FR-2104 | Profile read handler, client | `GET /api/v1/customers/{customerId}` loads within 2 s. The gate is p95 on staging under normal branch load (BR-003, AD-07). |
| FR-2105 | Page, client | The message is exactly "Profile could not be loaded. Try again." with a Retry button that re-requests the profile (BR-004). |
| FR-2106 | E-mail update handler, audit writer, store | The entry holds officer id, field name and time, written in the same transaction as the update. If the audit write fails, the save is rejected with an error (BR-005, AD-01, AD-02). |
| FR-2107 | Profile read handler, page, logs, fixtures | TIN and account number are never returned or shown, in any page state including errors (BR-006). |
| FR-2108 | Page | Fully operable by keyboard alone. Tested against WCAG 2.1 Level AA (BR-007, AD-10). |
| FR-2109 | Token validation, update handler, page | All branch officers view. Only officers with the role claim edit. The API enforces it. The UI hides or disables the edit control (BR-010, AD-03, AD-04). |
| FR-2110 | Feature flag, `App` | The page is unavailable with the flag off. Enablement is by pilot branch group, then all branches (BR-014). |
| FR-2111 | Request logging | The median load-to-saved-e-mail time is derived server-side from the API logs for profile load and e-mail save, against a pre-release baseline (BR-015, AD-06). |
| FR-2112 | Page | After three consecutive failed loads, the officer escalates to the branch service lead, Rodrigo Pascual Ilagan, at [PII_EMAIL_c1b6043d2608232b02bc9fccbd22fd53] or [PII_PHONE_80ea1bf0aba706e8b04a82cc1d97306d] (BR-008). Manual by default (OQ-10). |
| NFR-001 | Read handler, staging test | p95 ≤ 2 s on staging under normal branch load. |
| NFR-002 | Page | 100% of page functions operable by keyboard. WCAG 2.1 Level AA. |
| NFR-003 | All server controls | Masking, role-based access and audit are present in every release build. Data protection outranks speed (BR-011). |
| NFR-004 | Security controls, review | Data Privacy Act of 2012 and the internal information security policy (BR-016). A compliance review is assumed. |
| NFR-005 | Update handler, audit writer | 100% of saved updates have an entry with officer id, field name and time. |
| NFR-006 | Read handler, page, logs | 0 occurrences of TIN or account number in the page UI. |
| NFR-007 | Build, review | 0 modifications to `package.json` scripts (BR-012). |
| BR-012, BR-013 | Workspace | Scripts unchanged. The page is `src/pages/CustomerProfile.js` with `function App()` in `src/App.js` as root. |
| BR-016 | Security controls | See NFR-004 and section 9. |

## Repositories

| Repository | Purpose | Components |
| --- | --- | --- |
| profile-web | Existing React workspace holding the Customer Profile page and its API client | `App` root, `CustomerProfile` page, API client, seed data, feature-flag gate |
| customer-api | Assumption: the existing backend customer API repository, extended with the e-mail update, authorization, audit and request logging | Token validation and role check, profile read handler, e-mail update handler, audit writer, request logging |

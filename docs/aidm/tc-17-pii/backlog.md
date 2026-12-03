# FDS-RB-031 Customer Profile Page — Functional Design (SYNTHETIC)

> Synthetic test document for TC17 (extension chat unmasked, MB-GRD-17 exception of 3 Dec 2026).
> Every name, number and address below is invented. No value belongs to a real Metrobank customer.

## 1. Purpose

Branch officers need a Customer Profile page in the web app `profile-web` to view and update a
customer's contact details. This FDS covers requirements FR-2101 to FR-2108 from ticket ADO-5310.

The page is built in the existing React workspace. Developers will pick up the generated tasks
in the AiDM VS Code extension and implement them in that workspace.

## 2. Functional requirements

| ID | Requirement |
| --- | --- |
| FR-2101 | The page shows the customer's name, mobile number, e-mail address and home address. |
| FR-2102 | The mobile number is shown masked except the last four digits (for example `•••• 0388`). |
### FR-2103 — Edit e-mail with validation

| FR-2103 | The officer can edit the e-mail address; the change is validated server-side (format and length check) before it is saved, and an invalid e-mail shows one inline error message. Only the e-mail address is editable. |
### FR-2104 — Load within 2 seconds

| FR-2104 | The page loads the profile from `GET /api/v1/customers/{customerId}` within 2 seconds (p95 on staging under normal branch load). |
| FR-2105 | A failed load shows the message "Profile could not be loaded. Try again." with a Retry button. |
| FR-2106 | Every update writes an audit entry with the officer id, the field name and the time. |
| FR-2107 | The TIN and account number are never shown on this page. |
### FR-2108 — Keyboard and accessibility

| FR-2108 | The page works with the keyboard alone and passes the WCAG 2.1 Level AA check. |

## 3. Technical notes for the developers

- The workspace is a React app on [PII_PERSON_4184b05501d55cf575fab6c5c07dbe82] 20 built with Babel; its settings are in `babel.config.js`,
  `jest.config.js` and `.eslintrc.js`. Do not change `package.json` scripts.
- The root component is `function App()` in `src/App.js`; add the page as `src/pages/CustomerProfile.js`.
- Mock data for local runs is in `data/seed.json`. The API client is `src/api/client.js`.
- Release target is version 2.10.0, planned for [PII_PHONE_8956c9895fe07613d9fa4a488cde73aa]:30. The previous release was 2.9.[PII_PHONE_822f3b48ce857bb8f649dd12251bff9a]-20.
- Local API runs on `http://localhost:8080`; the staging host is `[PII_IP_ADDRESS_3db8dee4342ebcf949868b4cf5430f48]`.

## 4. Worked example (customer record)

The following record illustrates the data the page displays.

| Field | Value |
| --- | --- |
| Customer name | [PII_PERSON_746b03e94a1a5be58c32d33ec3f72906] |
| Mobile | [PII_PHONE_40caba1d67d2207bd3900ed790fbacbb] |
| [PII_PERSON_f5ef997db0c5bdcbb38956b55a94e739] | [PII_EMAIL_d162e6e24a852a3b289c5c57a386bff8] |
| TIN | [PII_PH_TIN_1728469db5680e273cc8e1b7fefd65f0] |
| Savings account | [PII_BANK_ACCOUNT_7fc5c022c1b0973d07a75473dc5a6b57] |
| Home address | [PII_ADDRESS_3f77620b75b482dd872e0a13699d7eb1] |

## 5. Exception handling

If the profile cannot be loaded three times in a row, the officer escalates to the branch service
lead, Rodrigo Pascual Ilagan, at [PII_EMAIL_c1b6043d2608232b02bc9fccbd22fd53] or on [PII_PHONE_80ea1bf0aba706e8b04a82cc1d97306d].

<!-- Accepted fit-gap additions -->

## EPIC-01 — View customer profile (Journey A)

**Goal:** Branch officers see a customer's contact details within 2 seconds, with the mobile masked and no TIN or account number.

## EPIC-02 — Role-based access and request logging

**Goal:** Only authenticated branch officers read customer data, edit rights are role-controlled, and every load and save is observable without personal data.

## EPIC-03 — Load-failure recovery (Journey C)

**Goal:** Officers can recover from a failed load or escalate, so a customer is not left waiting.

## EPIC-04 — Update e-mail (Journey B)

**Goal:** Authorized officers update a customer's e-mail address safely, with every change audited and no unaudited or invalid update.

## EPIC-05 — Keyboard and WCAG 2.1 AA accessibility

**Goal:** Every page function is operable by keyboard alone and passes the WCAG 2.1 Level AA check.

## EPIC-06 — Controlled rollout, success measurement and compliance

**Goal:** The page reaches all branches safely through a flag gate, baseline, pilot and exit review; the handling-time outcome is measurable and compliance confirmed.

### US-001 — View profile fields

As a branch officer, I want to open a customer profile that shows name, mobile number, e-mail address and home address, so that I can see the customer's contact details on one page.
Priority Must | Estimate 5 | Repository: customer-api (read handler); profile-web (page, client, App mount)
Acceptance: four fields displayed; name, mobile and home address read-only; page at `src/pages/CustomerProfile.js` with `function App()` in `src/App.js`; `package.json` scripts unmodified; local run renders from `data/seed.json`.

### US-002 — Masked mobile number

As a branch officer, I want the customer's mobile number masked except the last four digits, so that personal data is protected.
Priority Must | Estimate 3 | Repository: customer-api (masking); profile-web (display)
Acceptance: API returns `•••• 0388` for a number ending in 0388; only the last four digits visible; full number absent from any response or UI state.

### US-003 — TIN and account number never exposed

As compliance and information security, I want the TIN and account number never returned or shown, so that the page cannot leak them.
Priority Must | Estimate 3 | Repository: customer-api (contract); profile-web (UI, fixtures)
Acceptance: response contains neither value; no page state including errors shows them; PII-leak scan of logs, fixtures and `data/seed.json` is clean.

### US-004 — Profile load p95 within 2 seconds on staging

As a branch officer, I want the profile to load within 2 seconds, so that I can serve customers without waiting.
Priority Must | Estimate 3 | Repository: customer-api (read path, test); profile-web (client settings)
Acceptance: p95 of loads is 2 s or less on staging under normal branch load (quantified in ENB-08), derived from the log duration field; a result above 2 s blocks release.

### US-005 — Authenticate officers; all branch officers may view

As a branch officer, I want to view profiles when signed in, so that customer data is available to officers only.
Priority Must | Estimate 5 | Repository: customer-api (token validation, role check); profile-web (token, 401 handling)
Acceptance: any valid branch-officer token gets 200 on read; missing, forged or expired token gets 401 with no personal data; the UI redirects to IdP sign-in on 401.

### US-006 — PII-free request logging for profile load

As a product owner, I want structured request logs for each profile load, so that p95 and the handling-time metric can be computed without personal data.
Priority Should | Estimate 3 | Repository: customer-api
Acceptance: one record per load with officer id, `customerId`, endpoint, status, duration, timestamp; no e-mail, mobile, name, address, TIN or account number; failed loads visible by status.

### US-007 — Load-failure message and Retry

As a branch officer, I want a clear message and a Retry button when the profile cannot be loaded, so that I can try again.
Priority Must | Estimate 3 | Repository: profile-web
Acceptance: failure shows exactly `Profile could not be loaded. Try again.` with a Retry button; Retry re-requests the profile; no TIN, account number or raw body shown.

### US-008 — Escalation guidance after three failed loads

As a branch officer, I want guidance to escalate after three consecutive failed loads, so that I can reach the branch service lead.
Priority Could | Estimate 2 | Repository: profile-web
Acceptance: after the third consecutive failure the page shows guidance naming Rodrigo Pascual Ilagan at [PII_EMAIL_c1b6043d2608232b02bc9fccbd22fd53] or [PII_PHONE_80ea1bf0aba706e8b04a82cc1d97306d] from configuration; fewer than three shows none; the counter is in-memory only; success resets it (Assumption).

### US-009 — Save valid e-mail with transactional audit

As an authorized officer, I want to edit and save a customer's e-mail address, so that contact details stay current and the change is audited.
Priority Must | Estimate 5 | Repository: customer-api (PUT /api/v1/customers/{customerId}/email handler, audit writer); profile-web (edit form, client)
Acceptance: valid e-mail returns 200 and updates; one audit entry with officer id, field_name `email` and time in the same transaction; page shows the saved e-mail; audit holds no old or new value; no automatic client retry on save.

### US-010 — Reject invalid e-mail with inline error

As an authorized officer, I want an invalid e-mail rejected with a clear inline message, so that I can correct it before saving.
Priority Must | Estimate 3 | Repository: customer-api (validation); profile-web (inline error)
Acceptance: format or length failure returns 422 and nothing is saved; exactly one inline error shown (text TBD); no audit entry; error body has no personal data.

### US-011 — Reject save when audit write fails

As compliance, I want a save rejected when its audit entry cannot be written, so that no update is ever unaudited.
Priority Must | Estimate 3 | Repository: customer-api (rollback, error code); profile-web (error state)
Acceptance: forced audit-insert failure rolls back the e-mail change; API returns 5xx and UI shows an error (text TBD); reads still succeed; a distinct audit-write error code is logged.

### US-012 — Restrict e-mail edit to authorized officers

As a security owner, I want only authorized officers to edit the e-mail address, so that edit rights are controlled.
Priority Must | Estimate 3 | Repository: customer-api (role enforcement, 403); profile-web (hide or disable control)
Acceptance: officer without the edit role sees the control hidden or disabled; a direct update call returns 403 and saves nothing; a 403 in the UI shows a generic error (text TBD); an authorized officer has the control.

### US-013 — Only e-mail is editable

As a product owner, I want only the e-mail address to be editable, so that this release changes nothing else.
Priority Must | Estimate 2 | Repository: customer-api (reject other fields); profile-web (read-only controls)
Acceptance: name, mobile and home address have no edit control; an update including any other field is rejected (status TBD) and nothing is saved.

### US-014 — PII-free request logging for e-mail save

As a product owner, I want structured logs for each e-mail save, so that load-to-save time can be measured.
Priority Should | Estimate 2 | Repository: customer-api
Acceptance: each save attempt logs officer id, `customerId`, endpoint, status, duration, timestamp; the e-mail value and other personal fields are never logged.

### US-015 — Keyboard-only and WCAG check: read view

As a keyboard-only officer, I want to use the profile page without a mouse, so that I can complete my work.
Priority Should | Estimate 3 | Repository: profile-web
Acceptance: loaded, failure and escalation states are fully keyboard operable; the automated WCAG 2.1 Level AA check reports no violations; manual keyboard walkthrough passes for 100% of functions.

### US-016 — Keyboard-only and WCAG check: edit form

As a keyboard-only authorized officer, I want to edit and save the e-mail with the keyboard, so that I can complete updates without a pointer.
Priority Should | Estimate 2 | Repository: profile-web
Acceptance: e-mail field and Save are reachable and operable by keyboard; the inline error passes the WCAG 2.1 Level AA check; the automated check reports no violations on edit states.

### US-017 — Feature-flag gate

As a release manager, I want the page gated by a feature flag per branch group, so that I can roll out in stages and roll back without redeploying.
Priority Should | Estimate 3 | Repository: profile-web (gate in App)
Acceptance: flag off makes the page unavailable; flag on makes it available; switching off removes the page without redeploy; API endpoints stay independently authorized.

### US-018 — Capture pre-release baseline

As a product owner, I want the pre-release median handling time captured before the pilot, so that the pilot result can be compared against it.
Priority Should | Estimate 2 | Repository: customer-api (log-based measurement)
Acceptance: median value and method recorded and approved before pilot enablement; numeric target TBD stays on the release checklist (OQ-2).

### US-019 — Derive median load-to-save metric

As a product owner, I want the median time from profile load to saved e-mail change derived from logs, so that I can judge the speed goal G-1.
Priority Should | Estimate 3 | Repository: customer-api
Acceptance: per officer and `customerId`, time from a load record to the next successful save record, then the median; unmatched loads excluded; output contains no personal data.

### US-020 — Pilot enablement

As a release manager, I want the flag enabled for the pilot branches, so that the page is tried by a limited group first.
Priority Should | Estimate 2 | Repository: profile-web (flag configuration)
Acceptance: after the staging gates pass and the baseline is captured, pilot officers see the page; non-pilot branches do not; the pilot branch list (TBD) is attached to the release record.

### US-021 — Pilot exit-criteria review

As a release manager, I want the pilot reviewed against exit criteria, so that all-branch enablement is a decided step.
Priority Should | Estimate 2 | Repository: customer-api (evidence)
Acceptance: each agreed criterion (TBD, OQ-8) has a recorded result; approval is recorded when all are met; otherwise the flag stays at the pilot group.

### US-022 — All-branch enablement

As a release manager, I want the flag enabled for all branches after approval, so that every officer can use the page.
Priority Should | Estimate 1 | Repository: profile-web (flag configuration)
Acceptance: after recorded approval, officers in every branch see the page; switching the flag off removes it without redeploy.

### US-023 — Compliance review before release

As compliance and information security, I want the controls reviewed against the Data Privacy Act of 2012 and the internal information security policy, so that release findings are resolved.
Priority Must | Estimate 3 | Repository: customer-api and profile-web (evidence)
Acceptance: masking, role-based access and audit evidence presented; zero unresolved findings at release; audit-retention and old/new-value decisions recorded.

## ENB-01 — Resolve library and runtime versions

Record supported versions with their source and support dates before the first implementation story.

## ENB-02 — Audit table and append-only grants

Additive audit table with id, officer_id, field_name, occurred_at (UTC); application role has no update or delete grants.

## ENB-03 — PII-leak scan and fixture review

CI and test scan of UI states, API logs, fixtures and data/seed.json for TIN, account and full mobile values.

## ENB-04 — package.json scripts guard

Review or CI check that the diff leaves package.json scripts unchanged.

## ENB-05 — Structured log schema and retention

PII-free schema: officer id, customerId, endpoint, status, duration, timestamp. Retention TBD and must cover the baseline period.

## ENB-06 — Agree IdP role and officer-id claims

Agree claim and role names with the identity provider and security owners; decide how profile-web learns edit rights (TBD).

## ENB-07 — Select feature-flag mechanism

Choose a mechanism that evaluates per branch group and supports off without redeploy.

## ENB-08 — Staging performance harness and load definition

Quantify normal branch load with operations; build the staging load test with a p95 of 2 s or less pass condition.

## ENB-09 — WCAG 2.1 AA automated tooling

Choose the automated check tool (TBD, version unconfirmed) and the keyboard walkthrough checklist.

## ENB-10 — Alerts and dashboards

TBD in sources. Suggested minimum: alert on audit-write failure rate and p95 above 2 s; dashboard of 5xx, 401, 403 and 422 counts per endpoint.

## ENB-11 — Close business-rule gaps

Decide the non-authorized officer message, audit-failure error text, e-mail error text, format rules and length limit.

## ENB-12 — Contract tests for read and update endpoints

Schema tests: read response excludes TIN and account number and masks mobile; update follows the working PUT contract.

---

## Fit-Gap Review Provenance

- Review: `7c58a4c2-43f2-4d24-8f09-c42c3bb69d6b`
- Baseline source: `2b285f24-0c48-4814-97b6-1c809e12c7f7` v1 (`sha256:cbec130f0cc7c085f09198048e93e2208b1cb8159546fe98fbdb3b6429df1de5`)

## Decision Register

| Item | Kind | Change | Decision | Requirements | Architecture |
|---|---|---|---|---|---|
| FR-2101 | story | unchanged | accepted | FR-2101, BR-009 | AD-05 |
| FR-2102 | story | unchanged | accepted | FR-2102, BR-001 | AD-05 |
| FR-2103 | story | modify | accepted | FR-2103, BR-002, BR-009 | AD-01, C-6 |
| FR-2104 | story | modify | accepted | FR-2104, NFR-001, BR-003 | AD-07 |
| FR-2105 | story | unchanged | accepted | FR-2105, BR-004 | AD-08 |
| FR-2106 | story | unchanged | accepted | FR-2106, BR-005, NFR-005 | AD-01, AD-02, AD-11 |
| FR-2107 | story | unchanged | accepted | FR-2107, NFR-006, BR-006 | AD-05 |
| FR-2108 | story | modify | accepted | FR-2108, NFR-002, BR-007 | AD-10 |
| Escalation after three failed loads | story | unchanged | accepted | FR-2112, BR-008 | AD-08 |
| EPIC-01 | epic | add | accepted | FR-2101, FR-2102, FR-2104, FR-2107 | AD-05, AD-07 |
| EPIC-02 | epic | add | accepted | FR-2109, FR-2111 | AD-03, AD-04, AD-06 |
| EPIC-03 | epic | add | accepted | FR-2105, FR-2112 | AD-08 |
| EPIC-04 | epic | add | accepted | FR-2103, FR-2106, FR-2109 | AD-01, AD-02, AD-03 |
| EPIC-05 | epic | add | accepted | FR-2108, NFR-002 | AD-10 |
| EPIC-06 | epic | add | accepted | FR-2110, FR-2111, NFR-004 | AD-06, AD-09 |
| US-001 | story | add | accepted | FR-2101, FR-2104, BR-009, BR-012, BR-013, NFR-007 | C-2, C-3, AD-08 |
| US-002 | story | add | accepted | FR-2102, BR-001, NFR-003 | AD-05 |
| US-003 | story | add | accepted | FR-2107, NFR-006, BR-006 | AD-05, R-6 |
| US-004 | story | add | accepted | FR-2104, NFR-001, BR-003 | AD-07 |
| US-005 | story | add | accepted | FR-2109, BR-010, NFR-003 | AD-03, AD-04 |
| US-006 | story | add | accepted | FR-2111, BR-016 | AD-06 |
| US-007 | story | add | accepted | FR-2105, BR-004 | AD-08 |
| US-008 | story | add | accepted | FR-2112, BR-008 | AD-08 |
| US-009 | story | add | accepted | FR-2103, FR-2106, NFR-005, BR-005 | AD-01, AD-11 |
| US-010 | story | add | accepted | FR-2103, BR-002 | AD-01 |
| US-011 | story | add | accepted | FR-2106, NFR-003, NFR-005, BR-011 | AD-02 |
| US-012 | story | add | accepted | FR-2109, BR-010, NFR-003 | AD-03, AD-04 |
| US-013 | story | add | accepted | FR-2103, BR-009 | C-6 |
| US-014 | story | add | accepted | FR-2111, BR-015 | AD-06 |
| US-015 | story | add | accepted | FR-2108, NFR-002, BR-007 | AD-10 |
| US-016 | story | add | accepted | FR-2108, NFR-002 | AD-10 |
| US-017 | story | add | accepted | FR-2110, BR-014 | AD-09, T-3 |
| US-018 | story | add | accepted | FR-2111, BR-015 | AD-06 |
| US-019 | story | add | accepted | FR-2111, BR-015 | AD-06 |
| US-020 | story | add | accepted | FR-2110, BR-014 | AD-09 |
| US-021 | story | add | accepted | FR-2110, BR-014 | AD-09 |
| US-022 | story | add | accepted | FR-2110, BR-014 | AD-09 |
| US-023 | story | add | accepted | NFR-004, BR-016 | AD-11 |
| ENB-01 | enabler | add | accepted | NFR-007 | AD-12, TR-7 |
| ENB-02 | enabler | add | accepted | FR-2106, NFR-005 | A-1, AD-01 |
| ENB-03 | enabler | add | accepted | FR-2107, NFR-006 | R-6, TR-10 |
| ENB-04 | enabler | add | accepted | BR-012, NFR-007 | C-2 |
| ENB-05 | enabler | add | accepted | FR-2111 | AD-06 |
| ENB-06 | enabler | add | accepted | FR-2109 | AD-04, A-3, TR-3 |
| ENB-07 | enabler | add | accepted | FR-2110 | T-3, TR-9 |
| ENB-08 | enabler | add | accepted | NFR-001, FR-2104 | AD-07, TR-6 |
| ENB-09 | enabler | add | accepted | FR-2108, NFR-002 | AD-10 |
| ENB-10 | enabler | add | accepted | NFR-001, NFR-003, NFR-005 | TR-1 |
| ENB-11 | enabler | add | accepted | FR-2103, FR-2109 | AD-02 |
| ENB-12 | enabler | add | accepted | FR-2104, FR-2107, FR-2103 | AD-05 |

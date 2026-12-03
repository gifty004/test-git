# Product Requirements Document

> _AI-generated via LiteLLM (prd.md) — **unverified** until approved._

## 1. Document Summary and Product Vision

| Item | Detail |
| --- | --- |
| Product / feature | Customer Profile page (`profile-web`), ticket ADO-5310, covering FR-2101 to FR-2108 [TC17_fds_customer_profile.md] |
| Release | 2.10.0 [TC17_fds_customer_profile.md] |
| Source basis | FDS-RB-031 (synthetic functional design) [TC17_fds_customer_profile.md] and approved discovery answers. No separate Project Brief or approved BRD was supplied. |
| Status | Draft for delivery planning |

**Vision.** Branch officers view a customer's contact details and update the e-mail address quickly from one page. Customer data is protected first, through masking, audit and role-based access.

**Evidence conventions.**
- Facts from the FDS carry the [TC17_fds_customer_profile.md] label.
- Facts from discovery answers carry no label and are marked "Discovery".
- `Assumption:` and `TBD:` mark model-introduced content or gaps.

**Source-handling notes.**
- The FDS was prepared as a synthetic test document. Every name, number and address in it is invented.
- The FDS worked example contains TIN and account number values. Those values are deliberately not reproduced here, because FR-2107 forbids showing them on the page.

## 2. Problem Statement and Opportunity

- **Purpose (supplied).** Branch officers need a page in `profile-web` to view and update a customer's contact details [TC17_fds_customer_profile.md].
- **Business pain and urgency.** Known gap. Discovery deliberately recorded this as a known gap for now. TBD: business pain, urgency and the current manual process.
- **Opportunity (Discovery).** Reduce officer handling time for contact-detail updates, while protecting customer personal data under the Data Privacy Act of 2012 and the bank's internal information security policy.

## 3. Primary Users, Stakeholders, and User Needs

| Role | Need | Source |
| --- | --- | --- |
| Branch officer (view) | See name, masked mobile number, e-mail address and home address | [TC17_fds_customer_profile.md]; Discovery: all branch officers may view |
| Authorized officer (edit) | Update a customer's e-mail address with validation | [TC17_fds_customer_profile.md]; Discovery: only authorized officers edit |
| Officer using keyboard only | Complete all tasks without a mouse | [TC17_fds_customer_profile.md] |
| Branch service lead (Rodrigo Pascual Ilagan), escalation contact | Receive escalations after three consecutive failed loads. Contact: [PII_EMAIL_c1b6043d2608232b02bc9fccbd22fd53], [PII_PHONE_80ea1bf0aba706e8b04a82cc1d97306d] | [TC17_fds_customer_profile.md] |
| Compliance / information security | Compliance with the Data Privacy Act of 2012 and the internal information security policy | Discovery |
| Developers | Implement in the existing React workspace via AiDM VS Code extension tasks | [TC17_fds_customer_profile.md] |

## 4. Goals, Success Metrics, and Non-Goals

| ID | Goal | Metric | Target |
| --- | --- | --- | --- |
| G-1 | Faster officer handling of contact-detail updates (Discovery) | Page analytics: median time from profile load to saved e-mail change, compared with a pre-release baseline (Discovery) | TBD: no numeric target yet. A pre-release baseline must be captured. |
| G-2 | Fast profile load [TC17_fds_customer_profile.md] | Profile load time | Within 2 seconds |
| G-3 | Protect customer data first (Discovery) | Masking, audit and role-based access in place | 100% of updates audited. TIN and account number never displayed. |
| G-4 | Keyboard-only operation [TC17_fds_customer_profile.md] | Task completion without a pointer | All page functions operable |

**Priority rule (Discovery).** When trade-offs arise, data protection (masking, audit, role-based access) outranks update speed.

**Non-goals.**
- Editing any field other than e-mail address (Discovery).
- Displaying TIN or account number on this page [TC17_fds_customer_profile.md].
- Changes to `package.json` scripts [TC17_fds_customer_profile.md].

## 5. User Personas and User Journeys

**Personas.**
- *Branch officer:* views profiles.
- *Authorized officer:* views and edits e-mail.
- *Branch service lead:* escalation point.

**Journey A: view profile.**
1. The officer opens a customer profile.
2. The page loads from the API within 2 seconds.
3. The page shows name, masked mobile, e-mail and home address.

**Journey B: update e-mail.**
1. An authorized officer edits the e-mail address.
2. The change is validated, then saved.
3. An audit entry is written.

**Journey C: load failure.**
1. The load fails and the message "Profile could not be loaded. Try again." appears with a Retry button.
2. The officer retries.
3. After three failed loads in a row, the officer escalates to the branch service lead.

## 6. Release Scope and Priorities

**In scope for 2.10.0.**
- FR-2101 to FR-2108 [TC17_fds_customer_profile.md].
- Role-based access, e-mail-only editing, feature-flag rollout and analytics (Discovery): FR-2109 to FR-2112.

**Rollout (Discovery).** A feature flag, with a pilot group of branches first, then enablement for all branches. Training is not mentioned in the sources (TBD).

**Out of release.** Editing of name, mobile number and home address. Display of TIN or account number.

**Priorities.**
- Must: FR-2101, 2102, 2103, 2104, 2105, 2106, 2107, 2109.
- Should: FR-2108, 2110, 2111.
- Could: FR-2112 (escalation guidance in the UI). The escalation process itself is source-stated; only the on-screen presentation is optional.

Assumption: FR-2108 is Should rather than Must because the accessibility standard is undefined (TBD).

## 7. Functional Requirements

### 7.1 Requirements

| ID | Priority | Requirement | Acceptance notes |
| --- | --- | --- | --- |
| FR-2101 | Must | Show customer name, mobile number, e-mail address and home address [TC17_fds_customer_profile.md] | All four fields display for a loaded customer. Mobile is masked per BR-001. Name, mobile and home address are read-only (BR-009). |
| FR-2102 | Must | Mask the mobile number except the last four digits [TC17_fds_customer_profile.md] | Display follows the pattern `•••• 0388`. Only the last four digits are visible (BR-001). |
| FR-2103 | Must | Officer can edit the e-mail address. The change is validated before saving [TC17_fds_customer_profile.md]. Only the e-mail is editable (Discovery). | An invalid e-mail is not saved (BR-002). TBD: validation rules and error text. Each save triggers an audit entry (BR-005). |
| FR-2104 | Must | Load the profile from `GET /api/v1/customers/{customerId}` within 2 seconds [TC17_fds_customer_profile.md] | Load completes within 2 seconds (BR-003). TBD: measurement conditions and percentile. |
| FR-2105 | Must | Failed load shows "Profile could not be loaded. Try again." with a Retry button [TC17_fds_customer_profile.md] | Message text matches exactly. The Retry button re-requests the profile (BR-004). |
| FR-2106 | Must | Every update writes an audit entry with officer id, field name and time [TC17_fds_customer_profile.md] | Entry contains the three data points listed (BR-005). TBD: audit store and retention. |
| FR-2107 | Must | TIN and account number are never shown on this page [TC17_fds_customer_profile.md] | Neither value appears in any state of the page, including error states (BR-006). |
| FR-2108 | Should | Page works with keyboard alone and passes the team's accessibility checks [TC17_fds_customer_profile.md] | All functions are reachable and operable by keyboard (BR-007). TBD: the specific accessibility checks or standard. |
| FR-2109 | Must | Role-based access: all branch officers can view; only authorized officers can edit (Discovery) | A non-authorized officer cannot edit e-mail (BR-010). TBD: how authorization is determined and what message is shown. |
| FR-2110 | Should | Feature flag controls page availability: pilot branches first, then all branches (Discovery) | With the flag off, the page is unavailable. Enablement is per branch group (BR-014). TBD: flag mechanism and pilot branch list. |
| FR-2111 | Should | Capture page analytics for the median time from profile load to saved e-mail change (Discovery) | Load and save events are recorded so the median can be computed against a pre-release baseline (BR-015). |
| FR-2112 | Could | Support escalation after three consecutive failed loads [TC17_fds_customer_profile.md] | After three failed loads in a row, the officer escalates to the branch service lead, Rodrigo Pascual Ilagan, at [PII_EMAIL_c1b6043d2608232b02bc9fccbd22fd53] or [PII_PHONE_80ea1bf0aba706e8b04a82cc1d97306d] (BR-008). TBD: whether the app counts failures or this is a manual procedure. |

### 7.2 Business Rules

| ID | Condition | Outcome | Source |
| --- | --- | --- | --- |
| BR-001 | Mobile number is displayed | Masked except the last four digits, for example `•••• 0388` | [TC17_fds_customer_profile.md] |
| BR-002 | Officer edits the e-mail address | Validated before saving. TBD: validation rules and error message | [TC17_fds_customer_profile.md] |
| BR-003 | Profile is requested | Loads from `GET /api/v1/customers/{customerId}` within 2 seconds | [TC17_fds_customer_profile.md] |
| BR-004 | Profile load fails | Shows "Profile could not be loaded. Try again." with a Retry button | [TC17_fds_customer_profile.md] |
| BR-005 | Any update is made | Writes an audit entry with officer id, field name and time | [TC17_fds_customer_profile.md] |
| BR-006 | Page renders | TIN and account number are never shown | [TC17_fds_customer_profile.md] |
| BR-007 | Officer uses only the keyboard | Page works fully, and passes the team's accessibility checks | [TC17_fds_customer_profile.md] |
| BR-008 | Profile cannot be loaded three times in a row | Officer escalates to the branch service lead | [TC17_fds_customer_profile.md] |
| BR-009 | Officer attempts to edit any field other than e-mail | Not editable in this release | Discovery |
| BR-010 | Officer role | All branch officers view; only authorized officers edit | Discovery |
| BR-011 | Trade-off between data protection and update speed | Data protection (masking, audit, role-based access) takes priority | Discovery |
| BR-012 | Developers implement the page | Do not change `package.json` scripts | [TC17_fds_customer_profile.md] |
| BR-013 | Page is added to the workspace | Implemented as `src/pages/CustomerProfile.js`, with `function App()` in `src/App.js` as root component | [TC17_fds_customer_profile.md] |
| BR-014 | Release 2.10.0 rollout | Feature flag with a pilot group of branches, then all branches | Discovery |
| BR-015 | Success is measured | Median time from profile load to saved e-mail change, versus a pre-release baseline | Discovery |
| BR-016 | Personal data is handled | Must satisfy the Data Privacy Act of 2012 and the bank's internal information security policy | Discovery |

## 8. Non-Functional Requirements

| ID | Category | Requirement | Measurable target |
| --- | --- | --- | --- |
| NFR-001 | Performance | Profile load time [TC17_fds_customer_profile.md] | Within 2 seconds. TBD: percentile and test environment. |
| NFR-002 | Accessibility | Keyboard-only use [TC17_fds_customer_profile.md] | 100% of page functions operable by keyboard. TBD: named accessibility standard. |
| NFR-003 | Security | Data protection takes priority over speed (Discovery) | Masking, role-based access and audit present in every release build. |
| NFR-004 | Compliance | Data Privacy Act of 2012 plus internal information security policy (Discovery) | Zero unresolved compliance review findings at release. Assumption: a review is performed. |
| NFR-005 | Auditability | Audit entry per update | 100% of saved updates have an entry with officer id, field name and time. |
| NFR-006 | Data exposure | TIN and account number | 0 occurrences in page UI. |
| NFR-007 | Maintainability | No change to `package.json` scripts [TC17_fds_customer_profile.md] | 0 modifications to scripts. |

## 9. Data, Integrations, and External Interfaces

| Item | Detail | Source |
| --- | --- | --- |
| Customer API | `GET /api/v1/customers/{customerId}` | [TC17_fds_customer_profile.md] |
| API client | `src/api/client.js` | [TC17_fds_customer_profile.md] |
| Mock data | `data/seed.json` for local runs | [TC17_fds_customer_profile.md] |
| Local API host | `http://localhost:8080` | [TC17_fds_customer_profile.md] |
| Staging host | `[PII_IP_ADDRESS_3db8dee4342ebcf949868b4cf5430f48]` | [TC17_fds_customer_profile.md] |
| Customer data fields | Name, mobile, e-mail, home address (displayed). TIN and savings account appear in the FDS worked example but must not be shown. | [TC17_fds_customer_profile.md] |
| E-mail update interface | TBD: the update endpoint and payload are not specified in the sources. | n/a |
| Audit store | TBD: not specified. | n/a |

## 10. UX and Accessibility Requirements

- The page shows four fields: name, masked mobile, e-mail and home address (FR-2101, FR-2102).
- The e-mail field is the only editable control (FR-2103).
- The load-failure state shows the exact message with a Retry button (FR-2105).
- All interaction must work by keyboard alone (FR-2108).
- TBD: the accessibility standard, since the source says only "the team's accessibility checks".
- TBD: the visual design, the e-mail validation message, and the display for officers without edit rights.

## 11. Analytics and Observability Requirements

- **Success analytics (FR-2111, BR-015).** Page analytics capture the time from profile load to saved e-mail change, so the median can be compared with the pre-release baseline.
- **Baseline.** Assumption: the baseline is captured before the pilot starts.
- **Audit (FR-2106).** Every update is logged with officer id, field name and time.
- **Rollout.** Assumption: analytics can be segmented by pilot versus non-pilot branches. TBD: confirm the approach.
- **Failed loads.** Assumption: failed-load events are recorded, to support the three-failure escalation. TBD: confirm the approach.

## 12. Dependencies and Constraints

- **Release.** Version 2.10.0, planned for [PII_PHONE_8956c9895fe07613d9fa4a488cde73aa]:30 as given in the source. The release date is not clearly readable (TBD). The previous release is written in the source as 2.9.[PII_PHONE_822f3b48ce857bb8f649dd12251bff9a]-20, also not clearly readable.
- **Workspace.** A React app built with Babel. Settings are in `babel.config.js`, `jest.config.js` and `.eslintrc.js`. The source states a runtime version through a field that is not readable ("[PII_PERSON_4184b05501d55cf575fab6c5c07dbe82] 20"), so no runtime version is stated here (TBD). [TC17_fds_customer_profile.md]
- **Constraints.** Do not change `package.json` scripts (BR-012). Add the page at `src/pages/CustomerProfile.js` (BR-013).
- **Tooling.** Developers pick up generated tasks in the AiDM VS Code extension [TC17_fds_customer_profile.md].
- **Dependencies.** The customer API, the API client, the feature-flag capability and an authorization source for edit rights.
- **Compliance.** Data Privacy Act of 2012 and the internal information security policy (Discovery).

## 13. Risks and Mitigations

| ID | Risk | Mitigation |
| --- | --- | --- |
| R-1 | No numeric handling-time target or baseline, so success cannot be judged | Capture the baseline before the pilot and agree a target (Open Question OQ-2) |
| R-2 | The accessibility standard is undefined, so FR-2108 is not testable | Define the checklist before development (OQ-4) |
| R-3 | The authorization source for edit rights is undefined | Clarify with the security owner (OQ-5) |
| R-4 | E-mail validation rules are undefined | Agree rules and error message (OQ-6) |
| R-5 | The audit store is undefined, so the audit requirement could be met inconsistently | Specify before design (OQ-7) |
| R-6 | The sensitive TIN and account values appear in the FDS worked example and could leak onto the page or into test data | Exclude them from UI, logs and fixtures (FR-2107). Assumption: `data/seed.json` is reviewed for them. |
| R-7 | The problem and urgency are not documented | Keep as a known gap and revisit with the business owner (OQ-1) |
| R-8 | The release date is unclear | Confirm with release management (OQ-3) |

## 14. Open Questions

| ID | Question | Status |
| --- | --- | --- |
| OQ-1 | What is the business pain and urgency behind TC-17? | Known gap recorded in Discovery |
| OQ-2 | What numeric target for median handling time, and what baseline value? | Open |
| OQ-3 | What is the planned release date for 2.10.0? The source value is not clearly readable. | Open |
| OQ-4 | Which accessibility standard or checks apply? | Open |
| OQ-5 | How are "authorized officers" determined, and what do others see when they try to edit? | Open |
| OQ-6 | What are the e-mail validation rules and error message? | Open |
| OQ-7 | Where are audit entries stored, and for how long? | Open |
| OQ-8 | Which branches are in the pilot group, what exit criteria apply, and is training needed? | Open |
| OQ-9 | What endpoint saves the e-mail change? | Open |
| OQ-10 | Is the three-failure escalation system-enforced or a manual procedure? | Open |

## 15. Requirements Traceability

| Requirement | Goal | User need | Source |
| --- | --- | --- | --- |
| FR-2101 | G-1 | View contact details | [TC17_fds_customer_profile.md] |
| FR-2102 | G-3 | Protect personal data | [TC17_fds_customer_profile.md] |
| FR-2103 | G-1 | Update e-mail | [TC17_fds_customer_profile.md]; Discovery (scope) |
| FR-2104 | G-2 | Fast load | [TC17_fds_customer_profile.md] |
| FR-2105 | G-2 | Recover from load failure | [TC17_fds_customer_profile.md] |
| FR-2106 | G-3 | Auditability | [TC17_fds_customer_profile.md] |
| FR-2107 | G-3 | Protect TIN and account number | [TC17_fds_customer_profile.md] |
| FR-2108 | G-4 | Keyboard-only use | [TC17_fds_customer_profile.md] |
| FR-2109 | G-3 | Role-based access | Discovery |
| FR-2110 | G-3 | Controlled rollout | Discovery |
| FR-2111 | G-1 | Measure handling time | Discovery |
| FR-2112 | G-2 | Escalation after repeated failure | [TC17_fds_customer_profile.md] |
| NFR-001 to NFR-007 | G-2, G-3, G-4 | Performance, accessibility, security, compliance | [TC17_fds_customer_profile.md]; Discovery |
| BR-001 to BR-016 | Per rule | Per rule | See section 7.2 |

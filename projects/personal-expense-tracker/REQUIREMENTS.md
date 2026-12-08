# Personal Expense Tracker — Requirements

## 1. Purpose and scope

Specify the initial Personal Expense Tracker for recording money movements, understanding spending, and tracking a combined calculated balance. This specification defines product behaviour and review criteria.

**Approved** identifies requirements grounded in the approved brief, decisions, or explicit task requirements. **Proposed** identifies candidates for human approval. Open decisions appear in section 13. Proposed acceptance criteria are test designs and may depend on unresolved decisions.

## 2. Source documents

- [Product brief](PRODUCT_BRIEF.md), including objectives OBJ-01 through OBJ-07.
- P01-S02 task, including approved decisions DEC-01 through DEC-14, functional scope, financial rules, and candidate validation rules.
- P01-S02 review corrections, including DEC-15 through DEC-26 and REV-01 through REV-08. Later approved decisions refine the original brief and specification.
- [Agent instructions](../../AGENTS.md), [learning program](../../PROGRAM.md), and [engineering playbook](../../PLAYBOOK.md) govern the documentation workflow.

## 3. Approved decisions

| ID | Decision |
|---|---|
| DEC-01 | Transactions are independent. Refunds need no link to an original expense. |
| DEC-02 | Historical transactions can be edited and deleted. No audit trail is required. |
| DEC-03 | Reconcile by recording missing transactions or correcting existing records. Direct balance adjustments are unsupported. |
| DEC-04 | Transactions cannot precede opening balance initialization. |
| DEC-05 | Opening balance amount and initialization time are editable if existing transactions remain valid. |
| DEC-06 | A purpose's financial classification cannot change once used. Correcting a transaction can include choosing another purpose. |
| DEC-07 | Purposes can be archived while preserving historical records and calculations. |
| DEC-08 | Spending analysis defaults to the current calendar month and supports custom ranges. |
| DEC-09 | A valid transaction is accepted even if the calculated balance becomes negative. |
| DEC-10 | The five-second target applies to manual and assisted recording with existing purposes. |
| DEC-11 | Financial record recovery after device loss or replacement is mandatory. |
| DEC-12 | Offline recording and automatic synchronization are mandatory. |
| DEC-13 | Initially, each user can have one authorized active device. |
| DEC-14 | Account creation and authentication are mandatory at initial setup. Subsequent ordinary recording works offline. |
| DEC-15 | Include principal repayment as a separate classification. Record loan interest as an expense. |
| DEC-16 | Allow negative net spending in refund-only periods. |
| DEC-17 | Allow restoration of archived purposes. |
| DEC-18 | Trim purpose names and require them to be non-empty and case-insensitively unique per user. |
| DEC-19 | Classification remains immutable after first use, even after deletion of every associated transaction. |
| DEC-20 | Support INR only, with at most two decimal places. Reject excess precision without silent rounding. |
| DEC-21 | Require strictly positive transaction amounts. |
| DEC-22 | Allow positive, zero, and negative opening balances. |
| DEC-23 | Reject future transaction occurrence times and future initialization times. |
| DEC-24 | Include both start and end dates in custom date ranges. |
| DEC-25 | Recover successfully synchronized records after device loss or replacement and clearly communicate that unsynchronized records may be unrecoverable. |
| DEC-26 | At least 90% of typical recording attempts with existing purposes should finish within five seconds. Measure manual and assisted recording independently. Assisted recording remains conditional on feasibility. |

## 4. Functional requirements

Requirements in this section are approved unless marked **Proposed**.

| ID | Requirement |
|---|---|
| FR-01 | Create and view individual transactions, including historical transactions. |
| FR-02 | Record and display amount, occurrence date/time, direction, payment method, and purpose. Support incoming and outgoing movements, UPI, and cash. |
| FR-03 | Create and reuse purposes. Associate each purpose with a financial classification. The selected purpose determines the transaction classification. |
| FR-04 | Enforce classification immutability after first use, including after all associated transactions are deleted. Allow selection of a different eligible purpose when correcting a transaction. |
| FR-05 | Archive purposes. Exclude archived purposes from new selections and preserve existing transactions, their classifications, and historical calculations. |
| FR-06 | Initialize and edit the opening balance amount and initialization time, subject to existing transactions remaining valid. |
| FR-07 | Reconcile through missing or corrected transaction records. Direct balance adjustment is unsupported. |
| FR-08 | Update financial totals after creating, editing, or deleting transactions and update the combined balance after a valid opening balance edit. |
| FR-09 | Default analysis to the current calendar month and support custom date ranges. |
| FR-10 | For the selected period, show total income, gross spending, refunds, net spending, gross spending by purpose, and individual transactions. |
| FR-11 | Show the combined calculated remaining balance independently of the selected analysis period. |
| FR-12 | Support manual transaction recording independently of payment detection. |
| FR-13 | Support account creation and authentication during initial setup. |
| FR-14 | Support ordinary recording offline after initial setup. |
| FR-15 | Show synchronization status, including failures. |
| FR-16 | Recover successfully synchronized financial records for the authorized user after device loss or replacement. |
| FR-17 | Authorize a single active device per user and revoke the previous device's synchronization authorization when a replacement is authorized. |
| FR-18 | Edit and delete historical transactions. |
| FR-19 | Restore an archived purpose and make it available for selection again. |
| FR-20 | Require a valid purpose before saving a transaction. |
| FR-21 | Support account recovery. |
| FR-22 | Synchronize automatically when connectivity permits and automatically retry failed synchronization. |
| FR-23 | Clearly communicate that locally saved records may be unrecoverable after device loss or replacement if they have not synchronized successfully. |
| FR-24 | **Proposed (Should-have).** Detect completed UPI payments from supported applications. |
| FR-25 | **Proposed (Should-have).** Prompt the user to record the purpose of a detected payment. |
| FR-26 | **Proposed (Should-have).** Prefill available transaction information for user confirmation. |
| FR-27 | **Proposed (Should-have).** Prevent duplicate records from repeated detection of the same payment. |
| FR-28 | **Proposed.** Offer a manual synchronization retry as an optional supplement to automatic retries. |

## 5. Business rules and invariants

For a positive amount A, apply the following impacts. Amounts are validated under VAL-01 and VAL-02.

| ID | Classification | Income | Net spending | Balance | Status |
|---|---|---:|---:|---:|---|
| BR-01 | Income | +A | 0 | +A | Approved |
| BR-02 | Expense | 0 | +A | −A | Approved |
| BR-03 | Refund | 0 | −A | +A | Approved |
| BR-04 | Borrowing | 0 | 0 | +A | Approved |
| BR-05 | Internal transfer | 0 | 0 | 0 | Approved |
| BR-06 | Principal repayment | 0 | 0 | −A | Approved |

The following invariants are approved.

| ID | Rule |
|---|---|
| BR-07 | Gross spending sums expenses, including loan interest, in the selected period. Gross spending by purpose groups those expenses by recorded purpose. Net spending equals gross spending minus refunds and may be negative when refunds exceed gross expenses, including refund-only periods. Independent refunds leave gross expense attribution intact. |
| BR-08 | Internal transfers apply only within the tracked financial boundary. |
| BR-09 | Assign a unique transaction identity at creation without requiring a server connection. Preserve it for the record's lifetime independently of mutable financial attributes. Distinct transactions may have identical financial attributes. |
| BR-10 | Repeated synchronization of the same transaction creation preserves one record for that identity. |
| BR-11 | No transaction may occur before opening balance initialization. |
| BR-12 | Combined remaining balance equals opening balance plus all applicable recorded balance impacts, independent of the analysis period. Negative results are allowed. |

## 6. Validation requirements

Validation rules below are approved. Detailed direction and time policies remain open.

| ID | Rule |
|---|---|
| VAL-01 | Require strictly positive transaction amounts. |
| VAL-02 | Support INR only. Reject monetary values with more than two decimal places without silently rounding. |
| VAL-03 | Trim purpose names and reject empty names and case-insensitive duplicates within the user's purposes. |
| VAL-04 | Reject future transaction occurrence times. |
| VAL-05 | Require classification-compatible transaction direction. The detailed mapping requires review. |
| VAL-06 | Allow positive, zero, and negative opening balance amounts. |
| VAL-07 | Reject invalid operations without modifying previously valid state. |
| VAL-08 | Include both start and end dates in custom ranges and require the start date to be on or before the end date. |
| VAL-09 | Reject future opening balance initialization times. |

## 7. Non-functional requirements

| ID | Status | Requirement |
|---|---|---|
| NFR-01 | Approved | At least 90% of typical recording attempts with existing purposes should complete within five seconds. Measure manual and assisted recording independently. The assisted target applies if assisted recording is feasible. |
| NFR-02 | Approved | Persist records durably on the device before reporting recording success. Preserve saved records across application and device restarts, including while offline. |
| NFR-03 | Approved | Apply each financial record modification atomically. Failed operations preserve previously saved records and produce no partial financial effect. |
| NFR-04 | Approved | Preserve distinct transactions and accurate totals during retries and after synchronization succeeds. Count each transaction creation once. |
| NFR-05 | Approved | Recover successfully synchronized financial records with identities, attributes, and calculation effects intact. Recovery point and time objectives remain open. |
| NFR-06 | Approved | Preserve locally saved records during synchronization failure. |

## 8. Security and privacy requirements

| ID | Status | Requirement |
|---|---|---|
| SEC-01 | Approved | Require authentication at initial setup and enforce authorization for protected account and synchronization operations, including single-device authorization. Offline access policy details remain open. |
| SEC-02 | Approved | Protect financial data in transit and at rest. |
| SEC-03 | Approved | Exclude sensitive information from diagnostic logs. |
| SEC-04 | Approved | Minimize collection and retention to what the supported functionality needs. |
| SEC-05 | Approved | Require explicit user permission before accessing notifications if a future capability needs that access. |
| SEC-06 | Approved | Prevent users from reading, modifying, or deleting financial records belonging to another user. |

## 9. Acceptance criteria

These candidate system checks are for review. Criteria marked conditional depend on proposed rules or unresolved decisions.

| ID | Given | When | Then | Coverage |
|---|---|---|---|---|
| AC-01 | Opening balance 100 and period records for income 50, expense 40, unlinked refund 10, borrowing 20, and internal transfer 30, all within the boundary where applicable | The user views the period | Income is 50, gross spending is 40, refunds are 10, net spending is 30, the expense purpose still shows 40, all five records appear, and combined balance is 140 | FR-10, FR-11, BR-01–BR-05, BR-07, BR-08, BR-12 |
| AC-02 | AC-01's data with an opening time before all records | The user changes the expense from 40 to 60, deletes the refund, and adds a missing expense of 5 | After each operation, period gross/net spending and balance are respectively 60/50/120, 60/60/110, and 65/65/105 | FR-01, FR-07, FR-08 |
| AC-03 | Opening balance 10 and a valid expense of 15 at initialization time | The user saves it and then attempts a second transaction before initialization and an opening time edit after the saved expense | The first balance is −5. Both subsequent actions are rejected | FR-06, BR-11, BR-12 |
| AC-04 | An expense of 20 using an active purpose and no other expenses | The user archives the purpose and later restores it | While archived, the purpose is unavailable for new selection, and the expense, its classification, and gross spending of 20 remain intact. After restoration, the purpose is selectable again | FR-05, FR-19 |
| AC-05 | Records dated in and outside the current calendar month under the eventual timezone policy | The user opens analysis and selects a custom period | The initial view contains current-month records, the custom view contains records for that period, and the combined balance is the same in both views | FR-09–FR-11 |
| AC-06 | A valid custom range with records on both boundary dates and a saved valid state | The user selects the range and then submits a range whose start follows its end | Both boundary records are included. The reversed range is rejected and the previous valid state is preserved | FR-09, VAL-07, VAL-08 |
| AC-07 | Completed authenticated setup, no connectivity, and payment detection unavailable | The user manually records a cash or UPI transaction and restarts the application and device offline | Success is reported only after durable local save. The record has an identity without server contact and remains viewable with the same identity and calculation effects after restart | FR-02, FR-12, FR-14, BR-09, NFR-02 |
| AC-08 | Opening balance 100 and a locally saved expense of 20 whose successful sync acknowledgement is lost | Automatic retry submits the same creation, then a distinct expense with identical financial attributes is synchronized | The saved record survives the failed acknowledgement. After retry, one record gives gross and net spending of 20 and balance 80. After the distinct creation, two identities give gross and net spending of 40 and balance 60 | FR-15, FR-22, BR-09, BR-10, NFR-04, NFR-06 |
| AC-09 | A valid saved record and a failure injected during modification | The modification fails | The original record remains complete and financial totals show no partial effect | NFR-03 |
| AC-10 | Synchronized records, a locally saved record pending sync, and a replacement device after the original is lost | The user regains account access under the approved recovery policy and authorizes the replacement | Synchronized records recover with matching identities, attributes, and calculation effects. The previous device cannot synchronize, and the product clearly communicates that pending records may be unrecoverable | FR-16, FR-17, FR-21, FR-23, NFR-05, SEC-01 |
| AC-11 | A fresh setup without an authenticated account | The user attempts to finish setup and then completes account creation and authentication | Setup requires successful authentication before completion | FR-13, SEC-01 |
| AC-12 | A future notification-based capability with permission withheld | The capability attempts to use notifications | No notification data is accessed | SEC-05 |
| AC-13 | Opening balance 100 and period records for income 50, principal repayment 30, and loan interest 5 | The user views the period | Income is 50, gross and net spending are 5, refunds are 0, and combined balance is 115 | BR-01, BR-02, BR-06, BR-07, BR-12 |
| AC-14 | Opening balance 100 and an independent refund of 10 as the only period transaction | The user views the period | Income and gross spending are 0, refunds are 10, net spending is −10, and remaining balance is 110 | BR-03, BR-07, BR-12 |
| AC-15 | The user already has a purpose named Groceries | The same user tries to create a whitespace-only name or one entered as lowercase groceries with surrounding spaces | Both attempts are rejected and the existing purpose is preserved | FR-03, VAL-03, VAL-07 |
| AC-16 | A purpose was used and all associated transactions have since been deleted | The user tries to change its classification | The change is rejected and the original classification remains | FR-04, VAL-07 |
| AC-17 | A draft has otherwise valid transaction fields | The user saves it without a valid purpose | Saving fails and records and totals remain unchanged | FR-20, VAL-07 |
| AC-18 | Valid saved records with INR amounts | The user submits an INR transaction of 10.001 or an INR opening balance of 1.001 | Each input is rejected without rounding and prior saved values remain intact | VAL-02, VAL-07 |
| AC-19 | Otherwise valid initialization details | The user sets the opening balance to −25 INR at a valid time with no transactions | Initialization succeeds and the combined balance is −25 INR | FR-06, BR-12, VAL-06 |
| AC-20 | A defined current time and an existing valid state | The user submits a future occurrence time or a future opening balance initialization time | Each attempt is rejected and previously valid state is preserved | VAL-04, VAL-07, VAL-09 |
| AC-21 | User A is authenticated and User B owns a financial record | User A attempts to read, modify, or delete that record | Each operation is denied, no record details are disclosed, and User B's record remains intact | SEC-06 |
| AC-22 | A pending local record and a synchronization attempt that fails | The failure occurs and connectivity subsequently allows a retry | Failure is visible, the local record remains available, and automatic retry updates the status once synchronization succeeds | FR-15, FR-22, NFR-06 |
| AC-23 | The approved usability protocol and typical attempts with existing purposes | Manual and, if feasible, assisted recording are measured independently | At least 90% of attempts in each applicable mode complete within five seconds | NFR-01 |
| AC-24 | Conditional on approval of the detection capability and a supported application reporting a completed UPI payment with usable information | The payment is detected, the user confirms the prompted record with a valid purpose, and the same payment is detected again | The prompt requests the purpose and prefills available information for confirmation. Repeated detection produces no duplicate record | FR-24–FR-27 |
| AC-25 | An otherwise valid transaction and a valid saved state | The user submits a zero or negative amount, an amount in a currency other than INR, or, under the approved direction mapping, a direction incompatible with the chosen classification | Each attempted save is rejected and saved state is preserved | VAL-01, VAL-02, VAL-05, VAL-07 |

**Product success metrics.** The brief's approximate 90% transaction capture goal measures coverage. DEC-26 defines a separate 90% timing threshold for recording attempts. Capture methodology and the timing protocol still require review.

**Acceptance gaps.** Timing protocol, recovery objectives, sync timing and update/delete behaviour, detailed authorization and offline access, direction mapping, timezone semantics, and security verification remain open. FR-28 is proposed and its detailed verification depends on approval.

## 10. Requirements traceability

| Requirements | Source |
|---|---|
| FR-01–FR-02 | Brief scope, OBJ-02, DEC-02, P01-S02 functional requirements |
| FR-03–FR-05 | OBJ-02, OBJ-03, DEC-06, DEC-07 |
| FR-06–FR-08, BR-11–BR-12 | OBJ-04, OBJ-06, DEC-02–DEC-05, DEC-09 |
| FR-09 | OBJ-05, DEC-08 |
| FR-10 | OBJ-04, OBJ-05, OBJ-07, P01-S02 functional requirements |
| FR-11 | OBJ-06, P01-S02 functional requirements |
| FR-12, NFR-01 | OBJ-01, DEC-10, P01-S02 functional requirements |
| FR-13–FR-17, NFR-05, SEC-01 | DEC-11–DEC-14 and P01-S02 functional and quality requirements |
| BR-01–BR-05, BR-07–BR-08 | OBJ-03, OBJ-04, OBJ-06, DEC-01 and P01-S02 financial rules |
| BR-06, BR-09–BR-10 | P01-S02 financial rules |
| VAL-01–VAL-09 | DEC-18, DEC-20–DEC-24 and P01-S02 review clarifications |
| NFR-02–NFR-04, SEC-02–SEC-05 | P01-S02 quality requirements |
| FR-18 | DEC-02, REV-06 |
| FR-19 | DEC-17, REV-03 |
| FR-20 | OBJ-02, REV-05 |
| FR-21 | P01-S02 functional requirements, REV-06 |
| FR-22, FR-28 | DEC-12 and review synchronization clarification |
| FR-23, FR-16, NFR-05 | DEC-11, DEC-25, REV-02 |
| FR-24–FR-27, SPIKE-01 | OBJ-01, REV-08 |
| FR-04, FR-05 | DEC-19, REV-03 |
| BR-02, BR-06, BR-07 | DEC-15, DEC-16, REV-07 |
| BR-09, BR-10, NFR-04 | REV-04 and review synchronization clarification |
| NFR-01 | DEC-10, DEC-26 |
| NFR-02, NFR-06 | DEC-12 and review local persistence clarification |
| SEC-06 | REV-01 |

## 11. Out-of-scope capabilities

- Individual bank account and cash balances, investments, savings goals, comprehensive debt management, proactive budget enforcement, and guaranteed real-time synchronization with financial institutions.
- Direct balance adjustments and multiple authorized active devices per user in the initial release. Audit history is outside the initial requirements.

## 12. Technical feasibility investigations

**SPIKE-01 (Proposed).** Automatic UPI detection is a candidate Should-have. A later bounded spike should determine whether payment detection and immediate recording prompts are feasible on the target platforms, what transaction information can be obtained, how duplicates can be prevented, and what permissions, privacy constraints, and platform restrictions apply. Use a limited set of representative payment scenarios and record observed capabilities, blockers, and open questions. API availability remains unverified. Integration selection is outside this spike definition. FR-24 through FR-27 remain conditional on feasibility and final priority approval.

## 13. Unresolved decisions

| ID | Question |
|---|---|
| U-01 | Is SPIKE-01 feasible, and what final priority should automatic UPI detection have? |
| U-05 | What purpose naming and editing policies apply beyond DEC-18 and DEC-19? |
| U-08 | What other opening balance validation boundaries apply beyond DEC-20, DEC-22, DEC-23, and DEC-04–DEC-05? |
| U-09 | What date/time and timezone semantics govern occurrence times, period boundaries, and the current calendar month? |
| U-10 | What usability testing protocol defines typical attempts, sample selection, and recording start and end points for DEC-26? |
| U-11 | How should transaction capture be measured, including the reference set and the distinction between transaction count and monetary coverage? |
| U-12 | What recovery point and recovery time objectives apply? |
| U-14 | What timing and retry policies apply to synchronization, and how should updates and deletions synchronize? |
| U-15 | What detailed authentication, account recovery, and offline access policies apply? |
| U-16 | What detailed verification criteria apply to data protection, log exclusions, and data minimization? |
| U-17 | What direction mappings apply to each classification? |

Review resolutions are recorded in DEC-15 (U-02), DEC-16 (U-03), DEC-17 (U-04), DEC-19 (U-06), DEC-20 (U-07), and DEC-25 (U-13).

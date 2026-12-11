# Personal Expense Tracker — Domain Model

## 1. Scope and sources

The [approved requirements](REQUIREMENTS.md) at baseline `069fe66` and the [product brief](PRODUCT_BRIEF.md) define the product. This model records the agreed domain concepts and their responsibilities. DM-DEC-01 is a separate human-approved clarification from P01-S03. The proposed first-use representation and the open questions are identified below.

## 2. Concepts and identity

| Concept | Model | Definition, attributes and rationale |
|---|---|---|
| Transaction | Entity | An independent record of a financial movement. It has a unique identity, owner, purpose, amount, occurrence time, direction and payment method. The selected purpose determines financial classification. Its identity is assigned offline at creation and survives edits, synchronization and recovery. Identical financial attributes can belong to distinct transactions. The record can be corrected or deleted without requiring audit history. |
| Purpose | Entity | A reusable reason for a transaction. It has an identity, owner, normalized name, financial classification, active or archived state and persistent knowledge of first use. Its identity and historical associations survive archival and restoration. Name editing remains open. |
| User Account | Entity | The owner of financial records. Its independent identity defines the ownership boundary and persists through authorized device replacement and account recovery. |
| Opening Balance | Value object | The starting amount and initialization time for an account's tracked money. These two values describe it fully. A valid correction replaces the current value. |
| Money | Value object | A monetary amount and currency. Equality follows the monetary value in INR. The context determines whether the amount must be positive or may be zero or negative. |
| Financial Classification | Enumerated value | Income, Expense, Refund, Borrowing, Internal Transfer or Principal Repayment. Each has defined calculation effects. |
| Payment Method | Enumerated value | UPI or Cash. Describes how the movement occurred. |
| Transaction Direction | Enumerated value | Incoming or Outgoing. Describes the direction of the movement and must be compatible with its classification. The detailed mapping is open. |
| Occurrence Time | Value | When the financial activity happened. Used for temporal validation and to determine inclusion in analysis periods. |
| Date Range | Value object | A start date and an end date that together define an inclusive analysis period. Both may be the same date. |
| Remaining Balance | Derived value | The combined opening amount plus the balance effects of all currently recorded transactions for the user. It is independent of the analysis period. |
| Spending Totals | Derived values | Income, gross spending, refunds, net spending and gross spending by purpose for the selected period. These values follow from the transactions in that period. |

A purpose starts active and unused. An example representation is `hasBeenUsed`, initially false and permanently true after the first successful association. This is a modelling proposal for representing usage. The invariant that first use survives deletion is approved (FR-04, DEC-19).

## 3. Relationships and ownership

| From → To | Cardinality | Constraint |
|---|---:|---|
| User Account → Transaction | 0..* | An account may own no transactions. |
| User Account → Purpose | 0..* | An account may own no purposes. |
| User Account → Opening Balance | 0..1 | Optional during setup. Initialization is mandatory before recording transactions. |
| Transaction → User Account | 1 | Every recorded transaction has one owner. |
| Transaction → Purpose | 1 | Every recorded transaction has one valid purpose owned by the same account. |
| Purpose → Transaction | 0..* | A purpose may have no current transactions even after first use. |
| Purpose → User Account | 1 | Every purpose has one owner. |
| Purpose → Financial Classification | 1 | Every purpose has one classification, fixed after first use. |

All financial reads and mutations are within the authorized user's boundary (FR-20, SEC-01, SEC-06).

## 4. Invariants and validation

| ID | Rule | Source |
|---|---|---|
| INV-01 | Every transaction occurs at or after opening balance initialization. Check this on creation, correction and any opening balance correction. Both occurrence and initialization times must be at or before the applicable current time. | BR-11, VAL-04, VAL-09, FR-06 |
| INV-02 | A purpose's classification is immutable after its first successful association, including after all associated transactions have been deleted. An eligible replacement purpose determines the classification when a transaction is corrected. | FR-03, FR-04, DEC-19 |
| INV-03 | Transaction amounts must be strictly positive. All monetary inputs use INR with at most two decimal places. Reject excess precision without rounding. Opening balance may be positive, zero or negative. | VAL-01, VAL-02, VAL-06 |
| INV-04 | Trim purpose names and require a non-empty, case-insensitively unique name per owner. Every recorded transaction requires a valid same-owner purpose. Apply DM-DEC-01 when making or retaining an association. | VAL-03, FR-05, FR-19, FR-20, SEC-06 |
| INV-05 | Direction must be compatible with classification. A movement qualifies as an Internal Transfer only within the tracked financial boundary. | VAL-05, BR-08 |
| INV-06 | Preserve prior valid state on rejection or failure. A successful transaction save and the first-use change for its selected purpose are atomic, including when a correction selects a previously unused purpose. | VAL-07, NFR-03, P01-S03 |
| INV-07 | Analysis includes both date endpoints and requires start on or before end. The default is the current calendar month. Date conversion and timezone policy remain open. | VAL-08, FR-09 |
| INV-08 | Create identity offline and retain it throughout the transaction's lifetime. Retrying synchronization of the same creation yields one transaction and one financial effect. Distinct identities count separately even with identical financial attributes. | BR-09, BR-10, NFR-04 |
| INV-09 | Calculate totals from the rules in §7. Remaining balance can be negative and has no direct edit. Reconcile through missing or corrected records. | BR-01 through BR-08, BR-12, FR-07, FR-08, FR-11, DEC-09 |

## 5. DM-DEC-01 — Archived purpose associations

Human-approved P01-S03 clarification. Archival prevents new associations and preserves existing associations, classifications and historical calculations.

| Operation | Allowed |
|---|---|
| Create a transaction using an archived purpose | No |
| Correct a transaction amount while retaining its existing archived purpose | Yes |
| Change a transaction from an archived purpose to an active purpose | Yes |
| Change a transaction to a different archived purpose | No |
| Restore an archived purpose and subsequently select it | Yes |

Allowed operations remain subject to all applicable validation. Once a correction replaces an archived purpose, selecting that purpose again would be a new association and requires restoration.

## 6. Domain operations

All operations apply within the authorized owner's scope. Rejection leaves prior valid state intact (INV-06). Read-only calculations leave financial state intact even when inputs are invalid.

| Operation | Inputs and preconditions | State changes and postconditions | Invariants and failure behaviour |
|---|---|---|---|
| Initialize opening balance | Amount and initialization time. The account has no opening balance. | Set the opening value and enable recording. With no transactions, remaining balance equals the opening amount. | INV-01, INV-03, INV-09. Reject invalid inputs or an existing value. |
| Correct opening balance | Replacement amount and initialization time. An opening value exists and all existing transactions remain valid. | Replace the opening value and derive the revised remaining balance. Transaction records stay intact. | INV-01, INV-03, INV-06, INV-09. Reject invalid values or a time later than any recorded occurrence. |
| Create purpose | Name and approved classification, with a valid unique name for the owner. | Establish a new active, unused purpose with its own identity. | INV-02, INV-04, INV-06. Reject invalid names or classifications without creating a purpose. |
| Change purpose classification | Owned purpose and approved replacement classification. The purpose has never been used. | Update classification while preserving purpose identity. | INV-02, INV-06. Reject changes once first use has occurred, including after deletion of every associated transaction. |
| Archive purpose | Owned active purpose. | Mark archived and stop new selections. Preserve identity, usage, existing associations and calculations. | INV-02, INV-04, DM-DEC-01. Invalid requests leave purpose and records intact. |
| Restore purpose | Owned archived purpose. | Mark active and eligible for selection. Preserve identity, usage, existing associations and calculations. | INV-02, INV-04, DM-DEC-01. Invalid requests leave purpose and records intact. |
| Record transaction | Initialized opening balance, positive Money, occurrence time, direction, payment method and active same-owner purpose. | Establish identity offline. Durably save the transaction and record first use together before reporting success. Include the record in calculations. | INV-01 through INV-06, INV-08, INV-09. Failure leaves no new record, first-use change or calculation effect. |
| Correct transaction | Owned existing record and valid resulting fields. Retain an existing archived association or select an eligible active purpose as described in §5. | Preserve transaction identity. Atomically save the revised record and any first-use change for the selected purpose. Update the calculation effects. | INV-01 through INV-06, INV-08, INV-09, DM-DEC-01. On failure, retain the original record, totals and usage states. |
| Delete transaction | Owned existing transaction identity. | Remove its financial effects and association. Preserve the purpose's first-use history. | INV-02, INV-06, INV-09. Failed deletion preserves the prior record and totals. Synchronization policy for deletion remains open. |
| Calculate remaining balance | Initialized opening balance and the owner's recorded transactions. | Return the combined balance from §7 without changing records. | INV-08, INV-09. Without initialization there is no calculated balance. |
| Calculate spending analysis | Valid selected Date Range and owner's transactions. | Return in-range transactions, income, gross spending, refunds, net spending and gross spending by purpose. Leave the combined balance independent of the range. | INV-07 through INV-09. Reject invalid ranges and preserve prior valid state. |

Synchronization failure preserves successfully saved local records and their calculation effects. Automatic synchronization can retry independently (FR-22, NFR-02, NFR-04, NFR-06). Manual retry remains proposed (FR-28).

## 7. Financial calculations

For positive INR amount A, each transaction contributes the following. Gross spending by purpose groups the gross expense contribution by the selected purpose.

| Rule | Classification | Income | Gross spending | Refunds | Net spending | Balance |
|---|---|---:|---:|---:|---:|---:|
| BR-01 | Income | +A | 0 | 0 | 0 | +A |
| BR-02 | Expense | 0 | +A | 0 | +A | −A |
| BR-03 | Refund | 0 | 0 | +A | −A | +A |
| BR-04 | Borrowing | 0 | 0 | 0 | 0 | +A |
| BR-05 | Internal Transfer | 0 | 0 | 0 | 0 | 0 |
| BR-06 | Principal Repayment | 0 | 0 | 0 | 0 | −A |

Income, gross spending and refunds sum their respective contributions in the selected period. Net spending equals gross spending minus refunds and can be negative. Loan interest is an Expense. A refund is independent of the original expense and leaves gross spending by purpose intact. Internal transfers are limited to movements within the tracked boundary. Remaining balance is opening amount plus the sum of balance impacts for all applicable recorded transactions, regardless of the selected period (BR-07, BR-08, BR-12).

### Worked examples

Amounts are in INR. For balance calculations below, the listed transactions are the only recorded transactions unless a correction or retry is stated.

| Source | Inputs | Result |
|---|---|---|
| AC-01 | Opening 100, income 50, one expense 40, independent refund 10, borrowing 20, internal transfer 30. All records are in range. | Income 50, gross 40, refunds 10, net 30, gross for the expense purpose 40. Balance 100 + 50 − 40 + 10 + 20 = 140. |
| AC-02 | Apply to AC-01 in order. Correct expense to 60, delete the refund, then record an additional expense of 5. | Gross / net / balance after each step are 60 / 50 / 120, 60 / 60 / 110, then 65 / 65 / 105. |
| AC-03 | Opening 10, then a valid expense 15 at initialization time. | Gross and net 15. Balance 10 − 15 = −5. |
| AC-08 | Opening 100, expense 20 retried after a lost acknowledgement, then a distinct expense of 20 with identical financial attributes. | After retry, gross and net 20 and balance 80. After the distinct record, gross and net 40 and balance 60. |
| AC-13 | Opening 100, income 50, principal repayment 30, loan interest 5. All records are in range. | Income 50, gross and net 5, refunds 0. Balance 100 + 50 − 30 − 5 = 115. |
| AC-14 | Opening 100, independent refund 10 as the only transaction in range. | Income and gross 0, refunds 10, net −10. Balance 100 + 10 = 110. |
| AC-19 | Opening −25 with no transactions. | Combined balance −25. |

## 8. Logical responsibility boundaries

| Area | Responsibilities |
|---|---|
| Financial Tracking | Financial concepts, local validation, recording, corrections, deletion, classification, purpose lifecycle and calculations. Local financial validation and calculation work without network availability. Manual recording is independent of payment detection (FR-12, FR-14). |
| Account and Access Management | User identity and record ownership, authentication at initial setup, authorization including cross-user isolation, account recovery, and one authorized active device. Authorizing a replacement revokes the previous device's synchronization authorization (FR-13, FR-17, FR-21, SEC-01, SEC-06). |
| Synchronization and Data Recovery | Sync status and failure visibility, automatic retries, prevention of duplicate creations and recovery of successfully synchronized records with identity, attributes and financial effects intact. Distinguish locally saved records from synchronized records and communicate that unsynchronized records may be unrecoverable after loss (FR-15, FR-16, FR-22, FR-23, NFR-04 through NFR-06). |

These areas describe responsibilities at the domain level and leave implementation and deployment boundaries open.

## 9. Unresolved decisions

| Source | Open matter |
|---|---|
| U-01 | Automatic UPI detection feasibility and final priority. SPIKE-01 and FR-24 through FR-27 remain proposed. |
| U-05 | Purpose naming and editing policies beyond approved normalization, uniqueness and classification restrictions. |
| U-08 | Additional opening balance validation boundaries beyond approved currency, precision, sign and time constraints. |
| U-09 | Occurrence and initialization time semantics, date conversion, timezone, current month and period boundaries. |
| U-10 | Usability protocol for the approved five-second target, including typical attempts, samples and timing start and end points. |
| U-11 | Transaction capture methodology, reference set, count coverage and monetary coverage. |
| U-12 | Recovery point and recovery time objectives. |
| U-14 | Synchronization timing and retry policy, including edits and deletions. |
| U-15 | Detailed authentication, account recovery and offline access policies. |
| U-16 | Verification criteria for financial data protection, diagnostic log exclusions and data minimization. |
| U-17 | The detailed direction mapping for each financial classification. |

Additional questions for human review include the response to repeated archive or restore requests, whether classification editing is available while an unused purpose is archived, and how permanent first-use knowledge is recovered when all associated transactions were deleted. Purpose renaming remains within U-05.

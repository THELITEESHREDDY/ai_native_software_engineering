# Personal Expense Tracker — Product Brief

## 1. Problem statement

Individuals struggle to maintain accurate and meaningful records of their personal spending. Existing payment histories do not adequately capture transaction purposes or distinguish expenses from other movements of money.

Manual recording requires repetitive effort and interrupts everyday activities, resulting in incomplete records and limiting users' ability to understand spending and make informed financial decisions.

## 2. Intended users

Individuals who:

- Struggle to consistently record their financial transactions.
- Primarily use digital payments, particularly UPI, and occasionally cash.
- Want to understand where their money is being spent.
- Find existing manual recording workflows inconvenient.

Initial discovery is based on the project owner's personal experience. Broader user needs remain unvalidated.

## 3. Observed user behaviour

- Makes approximately 2–20 payments per day.
- Prefers recording expenses immediately after payment.
- Frequently skips recording because of repetitive data entry and application switching.
- Reviews spending retrospectively to inform budgeting decisions.

## 4. Product objectives

- **OBJ-01:** Minimize transaction recording effort.
- **OBJ-02:** Preserve the purpose of financial transactions.
- **OBJ-03:** Distinguish expenses and income from other money movements.
- **OBJ-04:** Provide accurate spending totals based on recorded transactions.
- **OBJ-05:** Enable spending analysis over custom date ranges.
- **OBJ-06:** Provide a combined remaining balance.
- **OBJ-07:** Support informed budgeting decisions through retrospective spending analysis.

## 5. Initial product scope

### In scope

- Recording incoming and outgoing money.
- Recording transaction purposes.
- Distinguishing income, expenses, transfers, refunds and borrowing.
- Supporting UPI and cash transactions.
- Viewing individual transactions.
- Calculating cumulative income and spending.
- Analyzing spending over custom date ranges.
- Maintaining a combined calculated balance.

### Out of scope

- Individual bank account and cash balances.
- Investment management.
- Savings goals.
- Comprehensive debt management.
- Proactive budget enforcement.
- Guaranteed real-time synchronization with financial institutions.

## 6. Preliminary success criteria

- Target transaction recording time of approximately five seconds.
- Approximately 90% transaction capture is considered acceptable initially.
- Users can determine how much they spent and for what purpose.
- Users can understand cumulative spending over a selected period.
- Financial calculations correctly distinguish different transaction purposes.
- Users can view their combined calculated remaining balance.

## 7. Domain principles

- Not every incoming transaction is income.
- Not every outgoing transaction is an expense.
- Internal transfers do not change combined available money.
- Refunds reverse expenses rather than create income.
- Borrowed money increases available money but does not constitute income.
- Remaining balance depends on opening balance and subsequent money movements.

## 8. Assumptions and unresolved questions

- Reducing recording effort will improve recording consistency.
- Improved spending visibility will support better financial decisions.
- The five-second recording target requires usability validation.
- Transaction coverage and monetary coverage may differ significantly.
- Incomplete transaction records can cause balance discrepancies.
- Balance correction and reconciliation requirements remain to be established.
- Presenting a recording option immediately after payment is a candidate solution whose feasibility remains unverified.

## 9. Product definition

A low-friction personal financial tracking product that helps individuals record the purpose of their transactions, understand their spending and maintain visibility into their remaining money.

The primary focus is spending awareness rather than comprehensive personal financial management.

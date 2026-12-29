# AI bank statement test: 4 leading AIs, 10,142 transactions

We gave four leading AI models, each in its most advanced version, five years of business bank statements and asked each one for a categorized ledger, category totals and a profit and loss. Then we checked every line against the answer key.

**All the data is invented.** The businesses, banks, people and transactions were made up for this test. Nothing here comes from a real client.

Full write-up: [Even the best AI gets bank statements wrong](https://binadesk.com/guides/ai-bank-statement-test/?r=gh1)

## The results

| | AI-1 | AI-2 | AI-3 | AI-4 | BinaDesk |
|---|---:|---:|---:|---:|---:|
| Transactions tested | 10,142 | 10,142 | 10,142 | about 3,600 | 10,142 |
| Mistakes | 1,744 | 2,892 | 4,706 | stopped | 0 |
| Mistakes per 100 transactions | 17 | 29 | 46 | | 0 |

Mistakes in each year:

| Year | Transactions | AI-1 | AI-2 | AI-3 | BinaDesk |
|---|---:|---:|---:|---:|---:|
| yearB-01 | 1,554 | 207 | 513 | 508 | 0 |
| yearB-02 | 1,625 | 228 | 637 | 462 | 0 |
| yearB-03 | 1,684 | 654 | 458 | 488 | 0 |
| yearC-01 | 1,607 | 28 | 434 | 357 | 0 |
| yearD-01 | 3,672 | 627 | 850 | 2,891 | 0 |
| **Total** | **10,142** | **1,744** | **2,892** | **4,706** | **0** |

We don't name the AI models. We tried AI-4 on 8 statement documents with about 3,600 transactions, including single months that are not part of the table above, and it left out more than 1,400 of them. On the first year of this test, for example, it read 894 of the 1,554 lines, filled each month's gap with a "reconciliation difference" line and read nothing in December, so we stopped testing it. Its answer is in `ai-4/`.

## How we counted

Every statement line counts once, however many answers got it wrong:

- a wrong date or a wrong amount (even 1 cent)
- a line left out, counted twice or made up
- a wrong category, or a payment counted as income or expense when it isn't one (for example a transfer between the business's own accounts, or a credit card payment)

Each range given instead of a total, and each wrong, estimated or made-up total, also counts once. "Unclear from document" is the right answer where the statement doesn't show what a payment was for.

## What's here

| Folder | What it holds |
|---|---|
| `statements/` | The five years of statements as the AIs got them: 12 monthly statements a year, scanned, rough on purpose. |
| `answer-keys/` | The right answer for every line: its date, amount and category, the category totals, each month's opening and closing balance, and the traps planted in the statements (a line printed again on the next page, lines cut off a page, a gap between months). The `.json` files hold the same, machine-readable. |
| `ai-1/`, `ai-2/`, `ai-3/` | Each AI's workbook for each year, exactly as it was given, with every mistake marked in pink. Hover over a pink cell to see what's wrong. The **Mistakes key** tab lists every mistake with the line it's on and why it's wrong. |
| `ai-4/` | AI-4's answer for the first year. |
| `binadesk/` | BinaDesk's workbook for each year, checked with the same answer key and the same counting. |

## About BinaDesk

[BinaDesk](https://binadesk.com/?r=gh1) uses AI to do the work, then checks every figure against your own documents before it reaches you. Send bank statements and get an Excel workbook with every transaction categorized and checked: [bank statements to Excel](https://binadesk.com/services/bank-statements/?r=gh1). Free for now.

You're welcome to use these files. Please credit BinaDesk and link to this page.

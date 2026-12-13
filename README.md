# Zenora: an event-driven, multi-tenant accounting engine

> Case study. The source code is private; this repository describes the problem, the design and the main technical decisions.

## The problem

Businesses that run several kinds of operations (sales, clinics, restaurants, contracting) usually end up with an accounting system bolted on afterwards. Each module posts to the ledger in its own way, entries drift out of balance, and reports get slower as the data grows. Running the same product for many companies adds two more needs: one company must never see another's data, and each company works in its own currencies, taxes and fiscal calendar.

## The solution

Zenora puts a single double-entry accounting core under every operational module.

- **Modules don't write journal entries.** They emit business events (an invoice issued, a payment received, a visit billed), and a rules engine turns each event into a balanced journal entry.
- **Every entry balances before it is saved.** Debits must equal credits, or the entry is rejected.
- **Strict tenant isolation.** Every record belongs to one tenant, and access is scoped to that tenant.
- **Multi-currency by design.** Each line keeps the original amount, the base-currency amount and the exchange rate used.
- **Tax built in.** VAT and withholding tax are part of posting; country e-invoicing (such as ZATCA in Saudi Arabia and ETA in Egypt) plugs in as a separate layer.
- **Fast reports.** Trial balance, general ledger, income statement and balance sheet are read from balances that are kept up to date as entries post.
- **Safe year-end.** Closing is guarded, and closed periods are locked against new postings.

## Architecture

```mermaid
flowchart LR
    subgraph Modules["Operational modules"]
        S[Sales]
        C[Clinics]
        R[Restaurants]
        K[Contracting]
    end

    S & C & R & K -->|business events| EB[(Event stream)]
    EB --> RE[Posting rules engine]
    RE -->|balanced journal entry| LV{Validate:<br/>debits = credits,<br/>period open,<br/>tenant scope}
    LV -->|ok| JL[(Journal)]
    LV -->|rejected| ER[Rejected with an error]
    JL --> BAL[(Incremental balances)]
    BAL --> REP[Reports:<br/>trial balance, ledger,<br/>income statement,<br/>balance sheet]

    RE --> TAX[Tax: VAT & withholding]
    TAX --> EINV[E-invoicing adapters<br/>ZATCA / ETA]

    CL[Year-end closing] --> JL
    CL -->|locks| PL[Period lock]
    PL -.-> LV
```

## Key technical decisions

1. **Events in, entries out.** Operational modules know nothing about debits and credits. Accounting rules live in one place, so a new module only has to emit events and declare its posting rules.
2. **Balance check at the boundary.** The ledger refuses any entry that doesn't balance, whichever module it came from. Errors surface at posting time, not at month-end.
3. **Three amounts per line.** Storing the original amount, the base amount and the rate keeps reports in the base currency exact, while the original transaction stays auditable.
4. **Incrementally maintained balances.** Account balances update as each entry posts, so reports don't re-sum the whole journal and stay fast as data grows.
5. **E-invoicing as a pluggable layer.** Country rules change often and differ a lot. Keeping them behind an adapter means the core ledger doesn't change when a new country or format is added.
6. **Closing as a guarded process.** Year-end closing checks preconditions, posts the closing entries and locks the period, so historical figures can't change after the fact.

## Screenshots

<!-- To add screenshots: put the images in a docs/ folder and remove the comment markers below.
![Dashboard](docs/dashboard.png)
![Trial balance](docs/trial-balance.png)
![Journal entry](docs/journal-entry.png)
-->

_Screenshots coming soon._

## Stack

Laravel (PHP)

---

Built by [Mahmood Awwad](https://github.com/ma7moodawwad).

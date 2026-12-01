# Balance confirmation letters seen so far

There's no standard format. Each bank's branch issues its own letter on request,
often signed and **scanned** (no text layer), sometimes weeks after the request.
Ask for: *"a balance confirmation as at 31 March <year> for all my accounts,
deposits and loans, with interest and AIT for the year, for the IRD"*.

**Tested with three banks so far** (Y/A 2025/26), all scanned, all read by
Claude into canonical JSON:

## DFCC Bank PLC: "Confirmation of Balances"

- Emailed by the branch as a scanned PDF (file name is a timestamp). Not
  password-protected.
- **Account details** table: type of account, account number, currency,
  balance as at 31-Mar, interest earned/charged (01-Apr to 31-Mar), Advance
  Income Tax (same period), joint party.
- **Loan details** table: loan number, date granted, currency, amount
  granted, capital outstanding as at 31-Mar, interest recovered, principal
  recovered (for the year).
- Note on the letter: amounts recovered for premature upliftment aren't
  shown. "Amount granted" can be more than what was released, e.g. a housing
  loan released in stages, so check the loan reconciliation.

## Sampath Bank PLC: "Confirmation of Account Balances"

- Scanned PDF. Not password-protected.
- One block per account: product name and currency, account number, open date
  (and closed date if closed), then **opening clear balance** (1 April),
  **interest for the period**, **WHT deducted for the period**, **clear balance as
  at 31-03**.
- Foreign-currency accounts (e.g. PFCA in USD) are shown in that currency, with
  WHT often 0. Convert to LKR for RAMIS.
- Interest and WHT per account match Sampath's yearly AIT certificates
  (`sl-wht-ramis`), so use `--wht` to cross-check.

## Nations Trust Bank PLC: "Balance Confirmation"

- Addressed to the Commissioner General of Inland Revenue, with a copy to the
  customer. A scanned (photographed) 2-page PDF. Not password-protected. The
  PDF has no text layer: each page is one embedded JPEG.
- Page 1: **fixed deposits** (type, deposit number, balance as at 31-03, with
  "(under lien)" on any FD pledged as loan security) and **savings accounts**
  (type, account number, balance). Then two interest tables for 1 April – 31
  March: FDs (gross interest, withholding tax, net interest) and savings
  (interest credited, withholding tax). Accounts with no interest are simply
  missing from those tables. Record interest 0, not null.
- Page 2: **loans**: reference number, capital paid, interest paid (both for
  the Y/A) and capital outstanding as at 31-03. **The letter gives neither the
  date granted nor the original amount**, so ask the user for them. For a loan
  granted inside the Y/A, outstanding + capital paid gives the original amount.
- **The letter doesn't state any FD principal.** Balance − net interest gives
  the principal only if the FD didn't roll over with capitalised interest.
  Always confirm the principal ("amount invested") with the user.
- Interest and AIT per account matched NTB's monthly AIT certificates
  (`sl-wht-ramis`) to the cent, once the certificate rows were grouped by
  account.
- A loan taken before the Y/A won't reconcile (granted − repaid this year ≠
  outstanding) because of repayments in earlier years. That is expected, but
  still put it to the user.

## Adding a bank

Most letters are scans, so a text parser rarely helps. A contribution is
usually a **short description** of the letter's layout, added to this file,
plus a **synthetic** canonical JSON example in `tests/fixtures/bank/canonical/`.
If a bank sends text PDFs with a stable layout, a parser can be added later
(see `CONTRIBUTING.md`). Never commit real letters or data.

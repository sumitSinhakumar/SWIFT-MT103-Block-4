# Decoding SWIFT MT103 Block 4 (Text Block): The Financial Payload

An interactive, self-contained technical reference and payload inspector for **SWIFT MT103 Block 4 (Text Block)**, designed for payments engineers, core banking architects, and financial integration specialists.

Built as a zero-dependency single-page web application (`index.html`), this repository overcomes formatting limitations on social publishing platforms by giving readers a live, hands-on environment to inspect cross-border wire payloads.

---

## Key Features

- **Two-Way Interactive Raw Payload Inspector:** Hover or click any tagged line (`:20:` through `-{}`) in the simulated SWIFT FIN message to inspect its format specification, sequence position, and parsed sub-components in real time.
- **Complete 21-Tag Reference Matrix:** Covers all **6 Mandatory (`M`)** and **15 Optional (`O`)** fields in standard transmission sequence, complete with real-world cross-border FX, correspondent banking, and FATF Travel Rule (`:50F:`) examples.
- **Instant Search & Category Filtering:** Filter fields dynamically by tag, field name, BIC, or functional group:
  - **Mandatory Only (`M`)** (`:20:`, `:23B:`, `:32A:`, `:50F:`, `:59:`, `:71A:`, `-{}`)
  - **Optional Only (`O`)**
  - **Correspondent Routing** (`:51A:` – `:57A:`)
  - **FX & Charges** (`:32A:`, `:33B:`, `:36:`, `:71A:`, `:71F:`)
- **One-Click Copy & Keyboard Navigation:** Copy the full raw MT103 Block 4 payload directly to your clipboard or step sequentially through tags using the inspector navigation controls.
- **Zero External Dependencies:** Pure semantic HTML5, CSS3, and vanilla JavaScript in a single `index.html` file—no build tools, frameworks, or CDNs required.

---

## Deploying to GitHub Pages

You can host this interactive guide live in under a minute using GitHub Pages:

1. Push `index.html` and `README.md` to the `main` branch of your GitHub repository.
2. Navigate to **Settings** &rarr; **Pages** in your repository.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Select the **`main`** branch and **`/ (root)`** folder, then click **Save**.
5. Once deployed, share your live `https://<username>.github.io/<repo-name>/` URL directly in your LinkedIn posts and articles.

---

## Block 4 Quick Structural Overview

Block 4 carries the financial settlement payload of an MT103 Single Customer Credit Transfer, bounded strictly by `{4:` and `-}`:

| Category | Key Tags | Purpose |
| :--- | :--- | :--- |
| **Transaction & Operation** | `:20:`, `:23B:`, `:23E:`, `:26T:` | Assigns the unique TRN, credit operation code (`CRED`), and execution rules (`SDVA`). |
| **Settlement & FX** | `:32A:`, `:33B:`, `:36:` | Defines the interbank value date, settlement currency/amount, original instructed sum, and FX rate. |
| **Ordering & Beneficiary** | `:50F:`, `:59:` | Identifies the debtor (FATF Travel Rule structured format) and ultimate creditor (IBAN/account & address). |
| **Correspondent Chain** | `:51A:`, `:52A:`, `:53A:`, `:54A:`, `:56A:`, `:57A:` | Orchestrates Nostro/Vostro liquidity and intermediary bank routing. |
| **Remittance & Charges** | `:70:`, `:71A:`, `:71F:`, `:72:`, `:77B:` | Conveys invoice details, fee bearer allocation (`SHA`/`OUR`/`BEN`), deducted fees, and regulatory notes. |

---

## Series Context

This module is **Part 4** of the technical breakdown series on the **SWIFT MT103 Message Structure**:
1. **Block 1 (Basic Header):** Session parameters, LT address, and sequence numbers.
2. **Block 2 (Application Header):** Input (`I`) vs. Output (`O`) routing, message type, timestamps, and priority.
3. **Block 3 (User Header):** Service type identifiers (`:111:`) and SWIFT gpi tracking (`:121:` UETR).
4. **Block 4 (Text Block):** Financial payload, routing correspondents, FX, and charges *(This Repository)*.

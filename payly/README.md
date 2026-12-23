# Payly

**Earlier Android version:** Private source code.

## Problem and solution

Built for a Manila-based lender whose collectors recorded cash payments by hand. The team needed to see what each collector received, what they handed in, and what borrowers still owed.

Payly connects field collections, daily settlements, and loan balances. Collectors can also submit leads. Owners and managers can review collection rates and collector reliability, export CSV reports, and use borrower scores to inform loan limits. Borrowers have a read-only mobile view of their own account.

## System flow

Conceptual workflow based on the public case study.

![Log a collection. The collector records the payment amount, method, and reference. Update the ledger. The payment updates the loan record. Reused reference IDs are flagged. Reconcile collections. Compare the day’s records with the collector’s GCash transfer and flag mismatches.](../assets/payly/system-flow.png)

## Preview

[![Payly owner overview: money collected today, the outstanding total, each collector's settlement status and two alerts.](https://www.prax.company/assets/payly-overview-DGO1AM5d.webp)](https://www.prax.company/work/payly)

## Earlier Android version

My original GitHub notes describe a private native Android admin app built with Kotlin. The current PRAX case study covers the broader collections platform above. These are the features documented for the earlier app.

- **Client Management**
  - Add and update client profiles
  - View loan terms, payments, and balances
  - Automatically calculates interest based on due dates and loan type
  - Flags **bad accounts** and shows **overdue clients**

- **Collector Oversight**
  - Assign collectors to branches or specific clients
  - Track daily collections and performance
  - View reports for each collector

- **Branch Support**
  - Manage multiple branches
  - Filter and organize reports by branch
  - View summary data per branch

- **Reports**
  - **Client Reports**: Overview of each client's loan status and payment history
  - **Collector Reports**: Collections handled by each collector
  - **Branch Reports**: Summary of loans, collections, and performance
  - Flag and view **bad accounts** across reports

- **Profit Tracking**
  - Calculates total interest collected
  - Displays profit per client, per branch, or across the entire operation
  - Helps visualize earnings and outstanding liabilities

- **Other**
  - Clean native Android interface built with Kotlin
  - Designed for internal use — not client-facing

[Read the PRAX case study](https://www.prax.company/work/payly) · [Back to projects](../README.md)

---

<p align="center">
  <strong>Want to talk about a project?</strong><br>
  <a href="mailto:rania.jarral@prax.company"><kbd>EMAIL ME</kbd></a>
  &nbsp;|&nbsp;
  <a href="https://www.linkedin.com/in/rania-jarral/"><kbd>CONNECT ON LINKEDIN</kbd></a>
</p>

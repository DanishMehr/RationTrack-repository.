# RationTrack J&K

A mobile-responsive, browser-based FPS monitoring dashboard for TSO D.K. Marg.

## Current functionality
- FPS directory containing 21 shops and the transcribed directory card totals.
- Local Excel/CSV import for beneficiary registers and transaction reports.
- Ration-card-number matching, pending/completed lists, coverage metrics and scheme summaries.
- Shop-wise session results and TSO summary export.
- Pending, completed and all-record Excel exports.
- Premium responsive interface, dark/light theme control, section navigation and table search.
- Duplicate beneficiary-ID and transaction-row detection, with a review list for transaction IDs absent from the selected beneficiary register.
- Print-friendly operational summary for filing or review.
- Persistent monthly FPS performance history stored locally as aggregate counts only, with CSV export and local history deletion.
- Duplicate beneficiary-ID detection and a session-only import audit log.

## Data and operational limitations
- No automatic APOSJK connection is configured.
- A matching ration-card number in a transaction report is not proof of a successful transaction. The current comparison does not independently classify successful, reversed, partial, or void transactions.
- Shop comparison results and audit metadata remain in the current browser session; they are not synchronised across devices or users.
- Source files are processed locally in the browser. The audit log records filenames and row counts, not beneficiary identifiers.
- The Excel parser is loaded from a third-party CDN, so importing and exporting Excel files requires an internet connection.
- Do not enter Aadhaar numbers, mobile numbers, passwords, biometric information, or other unnecessary personal data.
- This is an independent project and is not an official Government of Jammu & Kashmir application.

## Deployment
GitHub Pages is configured to publish the `main` branch from the repository root. The entry file is `index.html`.

Site: https://danishmehr.github.io/RationTrack-repository./

Automatic APOSJK integration would require written departmental authorisation, an official API/feed or other documented authorised interface, and a secure backend with authentication, access controls, audit logging, encryption and retention policies. GitHub Pages is static hosting and must not be used to store government credentials or beneficiary records.

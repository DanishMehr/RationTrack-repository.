# RationTrack J&K

Mobile-friendly static prototype for monitoring FPS distribution by comparing an FPS beneficiary register with an FPS transaction report.

## Current functionality
- Imports Excel/CSV files locally in the browser.
- Matches ration-card numbers between the beneficiary register and transaction report.
- Displays registered, matched and pending card counts, coverage and scheme summary.
- Masks ration-card numbers in the displayed lists.

## Important limitations
- This prototype does **not** connect automatically to APOSJK.
- Exact card-number matching does not determine whether a transaction was successful, reversed, partial, or void. Validate the official report's status fields and business rules before operational use.
- Files are processed in the browser; they are not sent to a server.
- Do not enter Aadhaar numbers, mobile numbers, passwords or biometric data.
- This is not an official Government of Jammu & Kashmir application.

## GitHub Pages
After making the repository public (if using GitHub Free), open **Settings → Pages**, choose **Deploy from a branch**, select **main** and **/(root)**, then save. The site should publish at:

https://danishmehr.github.io/RationTrack-repository./

For automatic APOSJK integration, obtain written departmental permission and an official API/feed or documented authorised integration. A secure backend, authentication, audit logging, encryption and retention controls are required. GitHub Pages alone must not store government credentials or beneficiary records.

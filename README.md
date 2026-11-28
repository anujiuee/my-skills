# My skills and reusable workflows

A collection of reusable decision workflows and agent instructions.

## Available workflows

| Workflow | Purpose | Setup status |
| --- | --- | --- |
| [NSE Daily Stock Rotation — v3](workflows/nse-daily-stock-rotation-v3.md) | Evidence-driven, read-only NSE cash-equity research with freshness, risk and approval gates | Requires your own data collector, configured data access and user-confirmed state |

## Using the NSE research workflow

1. Read the entire decision script before adopting it in your assistant or research environment.
2. Supply your own reviewed read-only collector and set `NSE_ROTATION_COLLECTOR` to its path. The referenced Python collector is **not included** in this repository.
3. Configure access to the stated market-data sources in your own environment. The pasted workflow names those sources; this upload does not verify connectivity, availability, or returned data.
4. Confirm your own cash, holdings, strategy status and risk limits. The published template starts unconfigured and contains no saved personal balance or trading history.
5. Follow the evidence and risk gates. Missing mandatory data means **NO NEW TRADE**. The workflow does not execute orders or guarantee profitable results.

The Markdown file is a workflow document, not an executable Python strategy or a packaged installable `SKILL.md`. It does not create a schedule, connect an account or place a trade. Configure those capabilities separately only if needed and explicitly authorized.

## Privacy

Do not commit credentials, broker/account information, personal portfolio state, private collector configuration or runtime evidence containing sensitive data. The shared document has its original private workspace path and confirmed personal financial state replaced with reusable setup instructions. Its research and risk rules are otherwise preserved.

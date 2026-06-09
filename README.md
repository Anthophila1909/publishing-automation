# publishing-automation
Playwright-based browser automation scripts for internal publishing operations at a German digital publishing company. Built to eliminate repetitive manual tasks across retail platforms — reducing daily admin work from ~30 minutes to a single script run.

## Skripts

# 1. KDP Price Automation (kdp-price-automation)
Automates price updates on Amazon KDP (Kindle Direct Publishing) across the DE marketplace.
What it does:

- Reads pricing data from CSV
- Authenticates via TOTP-based 2FA (no manual re-authentication required)
- Navigates KDP's admin interface and updates prices per title
- Handles locale-specific number formatting (e.g. 3.99 for EN locale)
- Built with a modular structure to support FR and UK marketplaces as additional accounts are onboarded

Tech: Node.js · Playwright · TOTP/OTP authentication · locale-aware formatting

# 2. OpenPublishing Price Automation (op-price-automation)
Reads a daily promotional CSV export from SixCMS and automatically creates pricing entries in the OpenPublishing admin interface.
What it does:

- Parses a structured CSV with ISBN, title, promotional price, start date, and end date
- Logs into the OpenPublishing backend
- Searches each book by ISBN, navigates to the pricing section
- Fills in the promotional price and date range, then saves
- Writes a structured log (ISBN – Title – Price – Start → SUCCESS/ERROR)

Tech: Node.js · Playwright · CSV parsing · .env-based credential management

## Stack
- Runtime: Node.js
- Automation: Playwright
- Auth: TOTP seed keys via otplib
- Config: .env files (credentials never committed)
- Logging: Plain-text structured logs per run

## Notes
These scripts run locally on Mac as part of a broader internal automation ecosystem. The codebase is private; this README serves as documentation and portfolio reference.
Build by Elena Würtz

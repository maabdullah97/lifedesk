# LifeDesk

LifeDesk is a local-first personal life management application for daily tasks, appointments, bills, subscriptions, renewals and measurable goals.

[![Automated Tests](https://github.com/maabdullah97/lifedesk/actions/workflows/test.yml/badge.svg)](https://github.com/maabdullah97/lifedesk/actions/workflows/test.yml)

**[Launch LifeDesk — Live Demo](https://maabdullah97.github.io/lifedesk/)**

## Application Showcase

### Dashboard — Light Mode

![LifeDesk Light Dashboard](dashboard-light.webp)

### Dashboard — Dark Mode

![LifeDesk Dark Dashboard](dashboard-dark.webp)

### Interactive Calendar

![LifeDesk Calendar](calendar.webp)

### Bills & Subscriptions

![LifeDesk Bills and Subscriptions](subscriptions.webp)

### Goal Tracking

![LifeDesk Goals](goals.webp)## Getting started

Open `index.html` in a current version of Microsoft Edge or Chrome. No server, account, API key, subscription or installation is needed. It starts with fictional example records. Choose **Start fresh** to create your own workspace.

## Features

- Dashboard with upcoming deadlines, priority items, goal progress and recurring commitments.
- Create, edit, complete, reopen and delete personal records; search and filter by status, type or category.
- Weekly, monthly and yearly recurrence. Completing a recurring record advances one occurrence while retaining completion history. Monthly/yearly recurrence preserves the original day of month, clamping to the last valid day when necessary.
- Month calendar with projected recurrence dates and `.ics` export for the next 12 months. The receiving calendar application controls actual notifications; there is no background reminder service.
- Bills and subscription estimates, with totals separated by currency (no conversion). Weekly cost is annualised using 52 weeks, then divided by 12. Due costs include one current overdue occurrence per item and projected future dates through 30 days, not an estimate of historical arrears.
- Measurable goals with incremental progress, custom categories and light/dark mode.
- Browser local storage, validated JSON restore, CSV export and backup.

## Technical architecture

Single self-contained HTML document with CSS and vanilla JavaScript. The deterministic logic handles dates, recurrence, totals, validation and serialization. The controller renders and updates the interface, stores the workspace locally and supports backups. No runtime dependencies or network requests. The application is not an AI model.

## Tests

Run `npm test` using Node.js 20+; no dependency installation required. The built-in test suite covers recurrence across month/year boundaries, date validation, mixed-currency totals, backup validation, calendar export, formula injection mitigation, local storage and controller interactions using a lightweight DOM adapter. The GitHub Actions workflow runs the same test suite on push or pull request. See `TESTING.md` for manual browser validation.

## Privacy & limits

Browser storage is local to the browser profile and file/origin. It is not encrypted by LifeDesk, is not shared across devices and can be cleared. Always export backups; JSON and CSV files are readable in plain text. Do not store passwords, bank details, ID numbers or sensitive documents. The workspace supports up to 1,000 current items and keeps the most recent 5,000 recurring-completion history records. Calendar projections do not guarantee notifications or an exact schedule in every external calendar client.

## Portfolio note

AI-assisted development. Automated logic and controller tests were run; live browser rendering and external calendar interoperability still need manual verification. Before public release, verify the manual checklist, review the code and choose a software licence. The working name has not been checked for trademark availability. No public deployment or production use is claimed.

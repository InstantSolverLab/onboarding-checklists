# Onboarding Checklists

Onboarding, offboarding and compliance checklists with due dates, signatures, attachments and certificate expiry alerts. Runs in your browser. Works offline. Nothing is uploaded.

**▶ Use it now: [instantsolverlab.github.io/onboarding-checklists](https://instantsolverlab.github.io/onboarding-checklists/)**

There is no account, no install and no server. Open the link, and everything you enter is saved in your own browser on your own computer.

---

## What it does

- **Checklists from templates.** Give a new hire, a leaver or a contractor a checklist, and every task's due date is worked out from their start date or last day.
- **Owners and due dates.** Each task belongs to HR, Manager, Employee, IT, Payroll or Safety. Due dates turn amber when they're within a week and red when they're overdue.
- **Signatures.** Mark a task as needing a signature, and the person signs with a mouse, finger or stylus. The signature, the signer's name and the date are saved with the task.
- **Notes and attachments.** Record what was done, when and by whom, and attach scanned forms or other files (up to 25 MB each).
- **Certificate expiry alerts.** Track first aid, WHMIS, forklift tickets, licences, insurance and work permits. Anything expiring within your warning window (30, 60, 90 or 120 days) shows up on the overview.
- **Overview.** See overdue tasks, tasks due in the next 7 days, open checklists and certificates that need attention on one page. A red badge on the Overview tab shows how many things are overdue.
- **Printable sign-off records.** Each checklist prints on its own page, with the person's details, who did each task and when, the captured signatures, blank lines for signatures still needed, and spaces for the employee and manager to sign. Print it, or save it as a PDF from your browser's print window.
- **Exports.** Download all tasks or all certificates as CSV files for Excel or Google Sheets, or every due date and expiry date as an `.ics` file for your calendar.
- **Backup and restore.** Download everything, including signatures and attachments, as one file. Restore it on another computer.

## Starter templates

| Template | Kind | Country |
|---|---|---|
| New hire onboarding (Canada) | Onboarding | Canada |
| New hire onboarding (United States) | Onboarding | United States |
| Offboarding | Offboarding | Any |
| Contractor onboarding | Onboarding | Any |
| Annual compliance review | Compliance | Any |

You can edit any template: rename tasks, add your own, reorder them, choose who does each one, and add guidance that shows up with the task. Due dates are set in days before or after the start date. For example, `-7` means a week before day one and `30` means the 30-day check-in. Offboarding templates count from the last day instead.

Editing a template never changes checklists you've already handed out. Use **Duplicate** to make versions for different roles.

> The starter templates are general checklists, not legal advice. Rules differ by province, territory and state and change over time, so check them against the official sources for where you operate.

## Getting started

1. Open [the app](https://instantsolverlab.github.io/onboarding-checklists/).
2. In **Settings**, enter your company name (it goes on printed records) and your own name (it's filled in as "done by"). Then choose your country and how much warning you want before a certificate expires.
3. Look over the starter templates in **Templates** and adjust them to fit your company.
4. Click **Add a person**, fill in their details and start date, and pick a checklist to start right away.
5. Tick tasks off as they happen. Keep an eye on the **Overview**.

Want to look around first? On the first screen, click **Try it with sample data**. You can remove it later from Settings with one click.

## Privacy and where your data lives

- Everything is stored in your browser's IndexedDB on the computer you're using. Nothing is sent anywhere.
- The page's Content Security Policy blocks all network requests, so the app can't upload anything even by accident.
- Data belongs to the browser and the address you opened the app from. A different browser, a different computer or a private window starts out empty.
- Clearing your browser's site data deletes your records. **Download a backup now and then** from Settings.
- If your browser blocks IndexedDB, the app falls back to simpler storage. In that case, attachments only last until you close the tab, and the app shows a warning.
- When someone leaves, you can **Archive** them instead of deleting them. Their records are kept, just out of the way.

## Using it offline

Once the page has loaded, it needs no internet connection: every feature works offline.

The site doesn't install itself for offline use, though, so whether it opens later without a connection depends on your browser's cache. To be sure you can always open it offline, keep a copy of `index.html` on your computer (see below).

## Running your own copy

The whole app is one self-contained HTML file. There is no build step and nothing to install.

- **On your computer:** download `index.html` and open it in your browser.
- **On your own site:** put `index.html` on any static host, such as GitHub Pages, Netlify or your intranet.

Each copy keeps its own data, because browsers store data separately for each address. To move records between copies, use **Download backup** in one and **Restore from backup** in the other.

## Browser support

Any current version of Chrome, Edge, Firefox or Safari, on desktop or mobile. You can sign with a finger or stylus on touch screens.

## License

[MIT](LICENSE) © 2026 Instant Solver Lab

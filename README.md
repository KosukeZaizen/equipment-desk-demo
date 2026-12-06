# Equipment Desk

English, single-PC classroom prototype. The interface is styled like a real
equipment register, but all employees, assignments and asset records are
synthetic. Each of the 32 asset IDs has a distinct real photograph, bundled locally.
Individual equipment-photo sources and licenses are in PHOTO-CREDITS.html.
Employee portraits are generated and are not photographs of actual employees.
Nothing is sent to a server. No QR reader, backend, account, or database is needed.

## Start
Extract the whole ZIP. Open index.html in Chrome or Edge. If storage is blocked
for file URLs, serve this folder locally (python3 -m http.server 8000) and open
http://localhost:8000. The photos are bundled for offline use. The same browser storage key as v2
is retained so existing loan states survive when the files are replaced in place;
a new extraction path may be treated as separate storage by the browser.

## Present
1. Open **Overdue returns** at the top. Use **View item** to jump to an exact
   asset or click any status summary to filter the inventory immediately.
2. Click **Clear filters**, search for **PC-001**, and check it out to **Alex Rivera**.
3. Click **Activity history** near the top. It already has 19 sample
   transactions. Checkout and return each add a separate record, including
   the transaction date and time, equipment, borrower, and staff member.
   Select **Show all** to see earlier records.
4. Reload on the same browser to demonstrate persistence. Return PC-001 and
   show that it is available again and that the return adds a new record.
5. Open **Employees** or click a name in the inventory or activity history.
   The profile shows the portrait, department, hire date, work email, and current loans.
   **Return reminder** opens a copyable draft listing the employee’s overdue assets.
   All email addresses use the reserved .example domain. The demo never sends mail.
6. Scroll down the register to show that the search and status bar stay visible.
7. Use **Reset** and confirm to remove your demo transactions and restore
   the original loans and 19 sample transactions. A reload alone does not reset data.

Transactions and loans use browser localStorage, not IndexedDB. Histories made
in a previous version at the same URL are retained. Older records remain plain
text because previous versions did not record exact timestamps or processing staff.

## GitHub Pages
This classroom prototype uses sample data only. It does not send email or transmit demo activity.
Each browser keeps its own state. Use Reset to restore the original loans and activity history.
Do not enter real employee data. GitHub hosts these static files and handles web requests under its [privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).
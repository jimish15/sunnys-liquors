# Sunny's Liquors

A bookkeeping app for daily sales, employee hours, net revenue and invoices.

- **Sales:** cash reported, cash collected, credit/debit and tax for each day, with week, month and year totals.
- **Employee hours:** weekly timesheets with check in, check out, hourly rate and pay.
- **Net Revenue:** monthly totals, month over month and year over year changes, and net profit.
- **Invoices:** invoice number, company, date and total, by month.

## Files

- `index.html`: the whole app (page, styles and code)
- `app-icon.png`: the icon

## Where records are kept

Records are kept on the device and, after signing in, in a private Firebase database, so every signed-in
device shows the same records. They are never stored on GitHub. Changes made without internet upload later.
The Firebase settings in `index.html` only name the project; they are not a password. Only a signed-in
account can read or change its own records. **Back up** and **Restore** show only until the records are online.

Never upload a backup file to this repository. It is public.

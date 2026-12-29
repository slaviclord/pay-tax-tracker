# Pay and Tax Tracker

For someone paid on a 1099. Add each paycheck and expense, and see roughly how much tax to pay and when.

## Use it

Double-click `index.html`. There is nothing to install.

- **Pay:** add each paycheck. It shows the approximate tax and the federal pay-by date.
- **Expense:** add each work cost when it happens. It lowers the tax.
- **Scan a receipt:** take or choose a photo. The tracker tries to fill in the date and total, and keeps the photo with the expense. Always check the numbers.
- **Miles:** add each work drive. The IRS mileage rate for that date turns it into an expense.
- **Tax payment:** record a payment of any size, at any time, or press **I paid this**.

The tax percentage starts at 30% and can be changed. It is a rough estimate, not a tax calculation or tax advice. The app does not send payments or file taxes.

## How to pay

The tracker has a short checklist for each:

- **IRS:** https://www.irs.gov/payments/pay-personal-taxes-from-your-bank-account
- **Illinois:** https://mytax.illinois.gov

Illinois is estimated at 4.6% of profit, and the rest of the percentage goes to the IRS.

## Put it online with GitHub Pages

1. Create a GitHub repository and upload `index.html` and this file.
2. Open **Settings > Pages**.
3. Choose **Deploy from a branch**, then `main` and `/ (root)`, and save.
4. Share the link GitHub shows.

## Records

Receipt photos stay on the device and are included in **Save backup**. Reading a receipt needs internet to download the text-reading tool ([Tesseract.js](https://github.com/naptha/tesseract.js), from jsDelivr), but the photo itself is not uploaded.

Records stay in the browser on the device where they were entered. They are not sent to GitHub or shared between devices. Use **Save backup** often. Never upload backup or spreadsheet files to GitHub, and don't enter client names.

## Updating the mileage rate

When the IRS sets a new rate, add a line to `MILE_RATES` near the top of the script in `index.html`, and update `RATES_KNOWN_THROUGH`. Rates are in tenths of a cent, so 76 cents is `760`.

# Business Management

A business management web app for a showroom or shop, shared by the owner and employees. It is built from the Pro Inventory app (Firebase Auth + Firestore) and keeps its core features:

- **Inventory**: Stock In / Out, hold and broken stock, shades / batches / godowns, item photos, Excel import and export
- **Add or take out stock from a photo or PDF**: read on the phone by the free reader (no API key, no cost)
- **Enquiries**: estimate memo, welcome and follow-up messages on WhatsApp / SMS
- **Tasks**: for the owner and for employees
- **Team**: employees, attendance In / Out, lunch breaks, shifts, late marks and overtime
- **Reports**: reorder list, dead stock, godowns, credit book (udhaar), day report, hours
- **Business Suite**: leads, billing (quotations and invoices), payroll, leave and more
- **Settings**: company name, admin password, join code, customer messages, themes and three languages (English, Hindi, Marathi)

## What is left out (compared with the Inventory repo)

- Geotracking and the employee movement log
- Geo-fence locations: attendance location, shop radius and extra places. Attendance is now marked with one tap, without GPS.
- Marketing and the AI Marketing Studio
- The tile calculator
- API keys: the Anthropic key in the developer console and in the WhatsApp message writer. Photos are read only by the free on-device reader.

## Files

| File | What it does |
| --- | --- |
| `index.html` | The app (login, dashboard, all windows) |
| `landing.html` | The public landing page |
| `app.js` | Login, inventory, attendance, tasks, developer console |
| `enquiry.js` | Enquiries, customer messages and the free photo reader |
| `suite.js` | Business Suite |
| `shop.js` | Reports and notifications |
| `ui.js`, `theme.js` | Layout, dashboard charts and themes |
| `i18n.js` | Hindi and Marathi translations |
| `pdfstock.js` | Reading products from PDFs |
| `firestore.rules` | Database security rules: publish them in Firebase → Firestore → Rules |

> **Note:** `app.js` still uses the same Firebase project as the Inventory app (`inventory-8c5ff`), so both apps share one database. These rules no longer include marketing, geo-fence places, the movement log or the AI key. If you publish them to that same project, those features stop working in the Inventory app. Give this app its own Firebase project before you publish its rules.

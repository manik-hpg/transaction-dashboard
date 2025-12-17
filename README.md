# Transaction Dashboard

An interactive HTML dashboard for visualizing payment gateway transaction data from Hero Plus.

## Features

- **Real-time Analytics**: View total, successful, and failed transactions with success rate
- **Interactive Filters**: Search and filter by status, payment type, merchant, and currency
- **Visual Breakdowns**: Transaction type, merchant, and currency distribution charts
- **Sortable Table**: Click column headers to sort transaction data
- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices

## How to Use

1. **Visit the Dashboard**: Open the hosted dashboard URL (provided after deployment)
2. **Upload Your CSV**: Click the "Upload Transaction CSV File" button
3. **Select File**: Choose your transaction CSV file from your computer
4. **Explore**: The dashboard will automatically populate with your data

## Privacy

- All CSV data is processed **locally in your browser**
- No data is uploaded to any server
- Your transaction data remains completely private
- You can use this dashboard offline by opening the HTML file directly

## CSV Format

The dashboard expects a CSV file with the following columns:
- Date
- Status (Success/Failed)
- Payment Type (DB, RG, RF, etc.)
- Merchant
- Amount
- Currency
- Card Brand
- Auth Code
- Extended Description
- (and other transaction fields)

## Technology Stack

- Pure HTML5, CSS3, and vanilla JavaScript
- No external dependencies or libraries
- Works in all modern browsers

## Development

To run locally:
1. Download `index.html`
2. Open it in any web browser
3. Upload your CSV file to view the dashboard

## License

Created for Hero Plus payment gateway transaction analysis.

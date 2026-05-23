# HBKU Materials Core Lab QR Usage Tracking App

## What this prototype does
- One QR code opens one smart web form.
- User selects Start Session or Complete Session.
- Start records name, HBKU email, PI, sample, technique, equipment, and automatic start time.
- Complete records automatic end time and calculates usage hours.
- Admin page exports completed and active logs as Excel-compatible CSV.

## How to test
1. Open `index.html` in Chrome or Edge.
2. Click Start Session and submit a test entry with an email ending in `@hbku.edu.qa`.
3. Click Complete Session, select the active session, and submit.
4. Open Admin / Export and download CSV.

## How to make one QR code
1. Upload this folder to SharePoint or an internal web server.
2. Open the `index.html` link.
3. Copy the link.
4. Generate one QR code from that link.
5. Print and place in the lab.

## Important note
This is a front-end prototype. It stores data in browser local storage for testing.
For live multi-user deployment, connect the form to Microsoft Lists / SharePoint / Power Automate or a small database backend.

## Files
- `index.html` - complete web app
- `equipment.js` - equipment list extracted from the uploaded Core Lab Excel file
- `equipment.json` - equipment list in JSON format

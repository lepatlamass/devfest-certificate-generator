# DevFest Douala Certificate Generator

A browser-based certificate generator for DevFest Douala 2026. Create one personalized certificate or generate a batch from Excel/CSV data.

## Features

- Live certificate preview
- English and French certificate text
- Attendee, speaker, volunteer, organizer, mentor, and partner roles
- Custom issue date, signatories, signature images, and logo
- Custom SVG certificate templates
- PDF, PNG, SVG, and ZIP exports
- Single and bulk certificate workflows
- Runs entirely in the browser with no server or account required

## Use the generator

Open `index.html` in a modern desktop browser, or serve the folder locally:

```sh
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

Internet access is needed on the first load for the generator's external fonts and XLSX, JSZip, and jsPDF libraries. The app stores configuration in browser local storage.

## Bulk generation

Choose **Bulk from Excel**, then select an `.xlsx`, `.xls`, `.csv`, or `.ods` file. The sheet should contain a header row. Supported column names include:

- `Name`
- `Role`
- `Track`
- `Certificate ID`

Split first/last-name columns can also be mapped. Select one of the available outputs:

- ZIP of PDFs
- One combined PDF
- ZIP of PNG images

A sample sheet can be downloaded directly from the bulk-generation panel.

## Custom templates

Upload a custom SVG in the **Template** settings panel. The generator replaces placeholders such as:

- `{{NAME}}`
- `{{BODY_1}}`
- `{{BODY_2}}`
- `{{TRACK}}`
- `{{CERT_ID}}`
- `{{ISSUE_DATE}}`
- `{{SIG1_NAME}}`
- `{{SIG2_NAME}}`

A default template SVG can be downloaded from the same panel.

## Privacy

Names, spreadsheet data, images, and generated certificates are processed locally in the browser. They are not uploaded by this application.

# FSCTP Supplier Portal Prototype

A responsive, interactive, single-page HTML prototype based on the supplied Figma screens. Annotation marks are not included in the interface.

## Run locally

Open `index.html` in a modern browser, or run `python -m http.server 8000` from this folder and visit `http://localhost:8000`.

## Demo behavior

- Login accepts any text in the email and password fields; both may be left blank.
- Home dashboard shows seeded example records and document status summaries.
- Documents lets you open a record or start a new record.
- Create new record opens a document-type chooser. Certificate is enabled; Compliance and Data show as coming soon.
- Certificate fields accept free text. Dates are optional and no file upload is required.
- Exit & Save saves the current draft to this browser and returns to Documents.
- Submit opens a confirmation dialog; success updates the Documents list.
- Records are stored in this browser using `localStorage`.

## Important prototype limitations

This is a front-end prototype only. Authentication is simulated; no credentials are checked. Uploaded files, if selected, are only validated in the browser and are not transmitted or stored. There is no server, database, email, identity verification, or production security. Connect these flows to a secure backend before real supplier use.

## GitHub Pages

Upload `index.html` and this `README.md` to the root of the GitHub repository. Enable GitHub Pages in **Settings → Pages**, using **Deploy from a branch**, branch `main`, folder `/ (root)`.

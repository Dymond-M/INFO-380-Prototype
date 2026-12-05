[README (1).md](https://github.com/user-attachments/files/35919526/README.1.md)
# FSCTP Supplier Portal Prototype

A responsive, interactive, single-page HTML prototype based on the supplied Figma screens and annotation sheet.

## Run locally
- Open `index.html` in a modern browser, or
- From this folder run `python -m http.server 8000` and visit `http://localhost:8000`.

## Demo behavior
- Sign in with any syntactically valid email address and any non-empty password.
- Home dashboard shows seeded example records and document status summaries.
- Documents lets you open a record or create a new certificate record.
- Certificate form validates required fields, issue/expiration dates, file type (PDF/JPG/PNG), and the 10 MB maximum.
- Exit & Save stores an in-progress draft. Submit opens a confirmation dialog; success updates the documents list.
- Records are stored in this browser using `localStorage`.

## Important prototype limitations
This is a front-end prototype only. Authentication is simulated; no credentials are checked. Uploaded files are validated in the browser but are not transmitted or stored. There is no server, database, email, identity verification, or production security. Connect these flows to a secure backend before real supplier use.

## GitHub
Create a new GitHub repository, then upload `index.html` and this `README.md`. Enable GitHub Pages in the repository's **Settings → Pages** to publish the static prototype.

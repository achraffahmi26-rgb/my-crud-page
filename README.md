# The Record Index — CRUD Records Manager

A small **front-end-only** CRUD exercise in plain HTML, CSS and JavaScript:
a login screen followed by a searchable, paginated table of records
(name + email) with add / edit / delete, persisted in the browser's `localStorage`.

> Learning/demo project. The login is a local demo check in the page source —
> it is not real authentication and must not protect real data.

<p align="center"><img src="docs/screenshots/02-main.png" alt="Records index" width="760"></p>

🎬 [Demo video](docs/demo.mp4) (12 s)

## Features

- **Login screen** (`index.html`) with inline error feedback, warm amber/graphite editorial theme.
- **Records table** (`crud.html`): add a name + email, in-page edit form (no browser prompts), delete with confirmation.
- **Validation**: email format check, duplicate-email rejection, inline status messages.
- **Safe rendering**: user input is rendered as text (`textContent`), never as HTML.
- **Search is preserved** after add / edit / delete; empty-state messages; responsive table with horizontal scroll on small screens.
- **Search** field filtering the displayed records.
- **Pagination** with Prev / Next controls.
- **Persistence** via `localStorage`, so records survive a page reload.
- **Logout** button returning to the login screen.

## Technologies

- HTML5, CSS3 (embedded styles), JavaScript vanilla (embedded scripts)
- `localStorage` for persistence — no backend, no dependencies, no build step

## Structure

```text
my-crud-page/
├── index.html            # Login screen (demo check)
├── crud.html             # CRUD table: add / edit / delete, search, pagination
├── docs/
│   ├── demo.mp4          # Demo video (12 s)
│   └── screenshots/      # Real captures of the app
├── .gitignore
└── README.md
```

## Run it

No installation needed. Serve the folder with any static server (or open
`index.html` directly in a browser):

```bash
python3 -m http.server 8000
# then open http://localhost:8000/
```

The demo credentials are defined in `index.html` and are intentionally not
republished here.

## Screenshots

| Login | Records index |
|---|---|
| <img src="docs/screenshots/01-login.png" alt="Login" width="430"> | <img src="docs/screenshots/02-main.png" alt="Records" width="430"> |

| Add record | Search |
|---|---|
| <img src="docs/screenshots/03-add.png" alt="Add" width="430"> | <img src="docs/screenshots/04-search.png" alt="Search" width="430"> |

| In-page edit | Mobile |
|---|---|
| <img src="docs/screenshots/05-edit.png" alt="Edit" width="430"> | <img src="docs/screenshots/06-mobile.png" alt="Mobile" width="240"> |

Demo video: [docs/demo.mp4](docs/demo.mp4) (12 s)

## Known limitations

- Demo-only login: the check and the logged-in flag live in the browser.
- Records are stored in one browser only; clearing site data deletes them.

## Possible improvements

- Move persistence behind a small REST API with real authentication.

## Author

Achraf Fahmi

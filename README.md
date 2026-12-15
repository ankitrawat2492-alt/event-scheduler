# Campus Event Scheduler

A campus event scheduling app with two parts:

1. **Live website** (`index.html`): works on GitHub Pages, no server needed.
2. **C backend version** (`c-backend/`): the capstone core in C (struct, file
   handling, clash detection) served over HTTP with the
   [Mongoose](https://github.com/cesanta/mongoose) library.

## Features

- Add events (name, venue, date, start and end time)
- Automatic clash detection (same venue, same date, overlapping time)
- Events sorted by date and time
- Search by name or venue
- Delete events

## Live website (GitHub Pages)

1. Push this repository to GitHub.
2. Go to **Settings → Pages**.
3. Under *Build and deployment*, choose **Deploy from a branch**, select
   branch **main** and folder **/ (root)**, then click Save.
4. After a minute the site is live at
   `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`

The website stores events in the visitor's own browser (localStorage).

## C backend version

1. Install GCC (MSYS2 / MinGW-w64 on Windows).
2. Download `mongoose.c` and `mongoose.h` from the Mongoose repository and put
   them inside `c-backend/` next to `main.c`.
3. Run `c-backend/run.bat` (Windows), or on Linux/macOS:
   ```
   cd c-backend
   gcc main.c mongoose.c -o events
   ./events
   ```
4. Open http://localhost:8000

Events are saved in `events.dat` by the C program.

## Structure

```
.
├── index.html        # live website (GitHub Pages)
├── c-backend/
│   ├── main.c        # C logic + HTTP API
│   ├── run.bat       # compile and run (Windows)
│   └── web/
│       └── index.html
├── README.md
└── .gitignore
```

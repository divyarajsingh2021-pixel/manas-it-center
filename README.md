# Manas IT Center

Website for **Manas IT Center**, a computer education institute in Mavli, Udaipur, Rajasthan offering **RS-CIT**, **RS-CFA**, and **Tally Prime** courses.

## Features

- Responsive single-page layout (`index.html`) with sections for About, Gallery, Courses, and Enrollment.
- Interactive institute photo gallery with modal lightbox preview (click outside or press `Esc` to close).
- Enrollment form with course and batch selection persisted locally in `localStorage`.

## Courses Listed

- **RS-CIT** — Basic computer skills (3 months)
- **RS-CFA** — Advanced financial accounting (4 months)
- **Tally Prime** — Accounting software and GST basics (2 months)

## Local Preview

Open `index.html` directly in a browser, or serve the folder locally:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Project Structure

- `index.html` — Single-page website (markup, styles, and JavaScript).
- `IMG-20251229-WA*.jpg` — Institute gallery images referenced via relative paths.

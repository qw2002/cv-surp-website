# CV-SURP websites, version 2 (Slate + advertisement site)

The earlier site (a local Python server that also took applications) is backed up, unchanged, in `../backups/website-v1-local-server-2026-12-18/` and the matching `.zip`. The working copy in `../website/` is also unchanged.

Version 2 has two parts.

## 1. `advertisement/` — the program website (static)

Four plain HTML pages with no server or database. To preview one, double-click `advertisement/index.html`. To host the site, copy the whole folder to any web host, such as an RPI department site.

| Page | Content |
|---|---|
| `index.html` | Overview, key facts, the five research fields, dates, housing, apply button |
| `research.html` | **Research fields and mentors.** For each mentor: research field, one-line description, name and title, and a link to their RPI faculty page. No specific projects. |
| `program.html` | The ten-week summer, week by week, living in Troy |
| `apply.html` | Eligibility, materials, selection, timeline, FAQ, apply button |

Before publishing, replace these placeholders in all four pages:

- `#slate-link`: replace with the Slate application URL. It is used in every "Apply" button.
- `[contact email to be added]`: replace with the program email. It appears in the footer and the FAQ; remove the surrounding `<span class="pending">` so it is no longer highlighted.
- Delete the "Private preview" bar and the `<meta name="robots" content="noindex, nofollow">` line when the site goes public.

## 2. `slate-submission/` — the one-page application, for RPI's Slate

Slate pages are built in Slate's own form builder, so this folder holds instructions for the Slate team, not pages they can upload.

- `submission-page.html` is a non-working preview of the single application page. It shows the exact wording, order, help text, and choices.
- `slate-build-spec.md` is the field-by-field specification. It covers:
  - field types, required fields, and export keys
  - page and confirmation text
  - recommendation letters, using Slate's built-in recommender requests
  - keeping demographics hidden from reviewers
  - eligibility and housing-subsidy flags
  - the Reader rubric and decision codes

## What changed from version 1

- Projects A–E were replaced by **five research fields**. Applicants rank one to three fields, and the specific project is set with the mentor after matching.
- Each mentor links to their RPI faculty page:
  - https://faculty.rpi.edu/leo-wan
  - https://faculty.rpi.edu/doug-swank
  - https://faculty.rpi.edu/pingkun-yan
  - https://faculty.rpi.edu/andres-munoz-rojas
  - https://faculty.rpi.edu/elizabeth-blaber
- The selection criterion "Fit with ranked projects" is now "Fit with the research fields ranked".
- Applications, letters, reviewer access, and exports now run in Slate, not on this computer.
- Everything else is carried over unchanged: eligibility, housing questions and the $1,400 subsidy rule, dates, and the FAQ.

## 3. `flyer/` — recruitment flyer (v2)

`CV-SURP-Flyer-2027-v2.pdf` is a one-page US Letter flyer listing the five research fields, not projects. To change it, edit `flyer.html` and print it to PDF from Chrome with margins set to None. Placeholders: program website address, Slate application link, contact email, and QR code. The old project-based flyer is still in `../website/flyer/`.

## 4. `share/` — ready-to-send packages

- `CV-SURP-Slate-application.zip`, for the RPI Slate team: the build spec, the form preview, and the advertisement site for context, with a README-FIRST.txt.
- `CV-SURP-website-review.zip`, for mentors and colleagues: the draft website and the flyer PDF, with a README-FIRST.txt asking each mentor to check their field, description, title, and RPI link.

Rebuild these zips after any edits; they are snapshots.

## 5. GitHub and the live draft site

- Repository (public): https://github.com/qw2002/cv-surp-website
- Live site (GitHub Pages): https://qw2002.github.io/cv-surp-website/
- Every push to `main` republishes the `advertisement/` folder automatically (`.github/workflows/pages.yml`), within about a minute.
- `slate-submission/` and `share/` are kept out of the repository by `.gitignore`.
- The site still carries a "Draft" bar and asks search engines not to list it (`noindex`). Remove both when it is final.

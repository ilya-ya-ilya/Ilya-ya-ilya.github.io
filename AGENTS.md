# Musings on Music — Publishing Guidelines

## Repository

- Website: https://musings.coolartists.cc
- Production branch: `main`
- Hosting: GitHub Pages
- Article directory: repository root
- Article index: `index.html`
- Shared stylesheet: `style.css`

## Article preparation

- Use only the author-approved final text.
- Preserve the author's tone, wording, paragraph structure, emphasis and source references.
- Do not introduce editorial changes during HTML conversion.
- Use a descriptive, unique, lowercase filename with underscores and an `.html` extension.
- Never rename existing published articles.

## Formatting

Use `enshittification_of_the_artists_life.html` and `what_is_fair_royalties.html` as primary precedents for short and long articles respectively.

Each new article must include:

- HTML5 document structure.
- UTF-8 encoding and responsive viewport declaration.
- Reference to the existing `style.css`.
- Browser page title and H1 article title.
- Publication month and year in italics.
- Properly marked and closed HTML paragraphs.
- H2 section headings where appropriate.
- Inline hyperlinks to approved sources; use `rel="noopener noreferrer"` for links opening in a new tab.
- Horizontal divider and back-to-essays link to `index.html`.
- A single Google Analytics tag in the head, copied from the current homepage or an existing compliant article (current measurement ID: G-DGPY7HLNXD).
- A horizontal divider followed by the existing Buttondown subscription section at the bottom, after the back link. Copy the existing heading, subtitle, form, label, email input, submit button and attribution without changing the endpoint (current account: ilia_egorov).

Both Google Analytics and the Buttondown subscription form are mandatory on every article and on the homepage. Do not duplicate either integration. Reuse the current configuration; do not introduce new analytics services, change account identifiers, or send newsletter emails as part of website publication.

Do not introduce new styling, fonts, frameworks, scripts or layout components without approval.

## Index update

- Add the new article at the top of the existing article list in `index.html`.
- Use the approved article title or a separately approved shorter title.
- Follow the existing anchor and line-break structure. Do not add dates or descriptions to the index.
- Ensure the new link appears exactly once.
- Preserve all existing links and their order.

## Protected files and functionality

Routine article publication must not modify:

- Existing article files.
- `style.css`.
- `musings-intro.js`.
- `CNAME`.
- Homepage analytics.
- Buttondown subscription form.
- Hosting or deployment configuration.

## Publishing workflow

1. Obtain approval of the final article text, title, publication date and any source links.
2. Read the latest repository state, including this file, the index, and the relevant article precedents.
3. Generate the new article HTML without changing the approved text.
4. Prepare the `index.html` update.
5. Validate both files: unique filename, correct title and date, HTML structure, source and internal links, shared stylesheet, exactly one Google Analytics tag and Buttondown form, and responsive layout.
6. Obtain explicit authorization to publish before uploading any new article contents to GitHub.
7. Commit both files together directly to `main`. Use a single atomic commit based on the current branch head; do not overwrite concurrent changes. For substantial design, game, or architectural changes, use a separately approved pull request.
8. Verify successful GitHub Pages deployment for the new commit.
9. Verify the live article, homepage link, back link, mobile layout, analytics tag, subscription form and existing intro functionality. Do not submit a test subscription without permission.
10. Return the permanent article URL and report anything that could not be verified.

The repository is public. Do not upload unpublished drafts, private notes or unapproved article content, including to branches or pull requests.

If publication or verification fails, report the issue and do not claim successful publication.

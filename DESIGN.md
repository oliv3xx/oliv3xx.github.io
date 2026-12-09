# DESIGN.md · Sofia Galindo portfolio

**Direction:** editorial magazine page. One ruled frame on tan paper, black ink, black project panels, a drop cap. Feels like a printed journal or library catalog, not an app. Inspired by an editorial template the owner shared (structure and mood only, no copied branding, images or copy).

Light and dark mode. Dark mode inverts: tan ink on warm black, panels become tan.

## Color

| Token | Light | Dark | Role |
|---|---|---|---|
| `--paper` | `#D6C08F` | `#1A1712` | Inside every cell; text on panels |
| `--ink` | `#15130F` | `#E2CC98` | Text, all rules, panel fill, links |
| `--muted` | `#4A402E` | `#B3A07A` | Dates, small labels, secondary lines |

No bright accent: ink is the accent. Contrast: ink 10.4:1 / 11.3:1, muted 5.7:1 / 7.0:1.

## Typography

- **Josefin Sans** (600, 400): name, nav, headings, numbers, small labels. Uppercase with letter-spacing for the brand, section titles and buttons.
- **Source Serif 4** (400, 600, italic): paragraphs, panel descriptions, the drop cap, contact values.

| Use | Size |
|---|---|
| Section title (PROJECTS) | 26px uppercase |
| Name (h1) | 24px |
| Panel title | 17px |
| Body | 17px / 1.6 |
| Panel text, nav | 15px |
| Labels, dates | 12 to 13px |
| Drop cap | 64px serif |

## Layout

Five rows, each thing once. No photo.

- Full page, edge to edge: tan paper fills the window and the horizontal rules run the full width.
- Content sits in a centered 1200px column inside every row (side padding at least 20 to 56px), so wide screens don't stretch it.
- Rows: `header` / `intro` / `projects` / `about | contact` / `footer`. The bottom row splits 1.4 : 1 with a vertical rule between.
- Tablet: panels 2 across. Phone (≤680px): one column, panels stacked, contact goes under about with a rule between.

## Components

- **Header:** small line icon (an open book with bar charts on its pages, ink stroke, 34px; 28px on phone), Projects · About · Resume, then the dark mode toggle after a rule.
- **Intro:** name in big uppercase Josefin, italic serif line, location, Resume link.
- **Panels:** 3 across, ink fill, paper text, 4px offset shadow, lift on hover. Title, optional screenshot, one or two lines, tools under a hairline. Whole panel clickable.
- **Project sheet (popup):** clicking a panel opens a native dialog styled like the page: sticky top bar (kind + Close), big uppercase title, italic one-line summary, uppercase links row (GitHub, files), a ruled facts row (Data, Tools, Status), an image gallery, then ruled blocks with a label column (The question, The data, What I did, What I found). Full screen on phone. Each project has a link like #wildlife-strikes. Project content lives in the `projects` array in the page script.
- **About:** heading and drop cap paragraph only.
- **Contact:** ruled lines like a form (label left, value right; value drops below when space is tight). All links.

## Imagery

Dashboard screenshots sit inside panels on a paper background. No icons, no emoji.

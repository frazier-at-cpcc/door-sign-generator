# Door sign generator

A single-page tool that builds a print-ready Central Piedmont office door sign: name and title, office hours, classes grouped by session, key term dates, and a "Make an appointment" QR code drawn from a booking link. It runs entirely in the browser. Nothing is uploaded, and entries are remembered only in the visitor's own browser.

## Publish on GitHub Pages

1. Create a repository and add `index.html` at the top level.
2. In the repository, open Settings, then Pages. Under "Build and deployment" choose "Deploy from a branch", pick `main` and `/ (root)`, and save.
3. After a minute the page is live at `https://<your-username>.github.io/<repository-name>/`.

There is no build step and no dependency to install.

## Make a sign

1. Fill in the six steps on the left. The preview on the right updates as you type.
2. For classes, open "Paste your section list from MyCollege", paste the rows copied from your faculty section list, and choose Import classes. Section, title, session dates, meeting time and room are read. Enrollment counts and census dates are ignored. Every row can be edited afterward.
3. Paste a booking link in Step 3. A link copied out of Outlook mail arrives wrapped by Safe Links; the page removes the wrapper so the QR code points straight at the booking page.
4. Choose Save as PDF. In the print window pick "Save as PDF" as the destination, Letter paper, margins None, and leave headers and footers off.

## Change the defaults

Everything the page opens with lives in two blocks near the bottom of `index.html`:

- `EXAMPLE` holds the sample sign (name, hours, classes, booking link, footer).
- `CALENDARS` holds the term dates behind the "Load Spring 2027 calendar" button. Add a new term by copying the Spring 2027 list and updating the button label and the `load-cal` line to match.

The Spring 2027 dates were taken from the academic calendar published at cpcc.edu on December 17, 2026. Withdrawal deadlines are not on that public calendar, so they are not in the list.

## Brand notes

The sign follows the Central Piedmont visual brand standards: Franklin Gothic type, full-strength Central Piedmont Gray and Gold, and the accessible pairings (white type on gray, black type on gold, gray type on white). The header and footer are the official flyer letterhead art, used unaltered.

The Franklin Gothic URW web fonts are licensed to the college, so they are not stored in this public repository. The page uses the brand fonts when they are installed on the computer, then the Franklin Gothic that ships with Microsoft Office, and switches to Arial when neither is there. To serve the brand fonts from the site, first confirm with Communications and Marketing that web hosting is covered, then add a `fonts` folder next to `index.html` holding `FranklinGothicURW-Boo.woff2`, `FranklinGothicURW-Med.woff2`, `FranklinGothicURW-Dem.woff2` and `FranklinGothicURW-Hea.woff2`. No code change is needed.

## Credits

QR codes are generated with qrcode-generator by Kazuhiko Arase (MIT license). "QR Code" is a registered trademark of DENSO WAVE INCORPORATED.

# Door sign generator

A single-page tool that builds a print-ready Central Piedmont office door sign: name and title, office hours, classes grouped by session, key term dates, and a "Make an appointment" QR code drawn from a booking link. It runs entirely in the browser. Nothing is uploaded, and entries are remembered only in the visitor's own browser.

## Publish on GitHub Pages

1. Create a repository and add `index.html` and the `fonts` folder at the top level.
2. In the repository, open Settings, then Pages. Under "Build and deployment" choose "Deploy from a branch", pick `main` and `/ (root)`, and save.
3. After a minute the page is live at `https://<your-username>.github.io/<repository-name>/`.

There is no build step and no dependency to install.

## Make a sign

1. Fill in the six steps on the left. The preview on the right updates as you type. Load the example, at the bottom of the form, shows a finished sign.
2. For classes, open "Paste your section list from MyCollege", paste the rows copied from your faculty section list, and choose Import classes. Section, title, session dates, meeting time and room are read. Enrollment counts and census dates are ignored. Every row can be edited afterward.
3. Paste a booking link in Step 3. A link copied out of Outlook mail arrives wrapped by Safe Links; the page removes the wrapper so the QR code points straight at the booking page.
4. Choose Save as PDF. In the print window pick "Save as PDF" as the destination, Letter paper, margins None, and leave headers and footers off.

## Change the defaults

The page opens with the personal fields blank. The Spring 2027 calendar and the college website and phone number are already filled in. Three blocks near the bottom of `index.html` hold this built-in content:

- `BLANK` is the starting state: the term, its calendar and the footer defaults.
- `EXAMPLE` is the finished sign that the Load the example button fills in.
- `CALENDARS` holds the term dates behind the "Load Spring 2027 calendar" button. Add a new term by copying the Spring 2027 list and updating the button label and the `load-cal` line to match.

The Spring 2027 dates were taken from the academic calendar published at cpcc.edu on December 17, 2026. Withdrawal deadlines are not on that public calendar, so they are not in the list.

## Brand notes

The sign follows the Central Piedmont brand guidelines: full-strength Central Piedmont Gray and Gold with the accessible pairings (white type on gray, black type on gold, gray type on white), and the print typography rules. Book is used for body copy, Medium for the bold weight, Demi for headlines only, and Baskerville italic for the callout.

Franklin Gothic URW and ITC New Baskerville are print fonts that the college cannot distribute, so the page serves their open counterparts from the `fonts` folder: Libre Franklin and Libre Baskerville. Both are under the SIL Open Font License, and the license texts are in that folder. Every visitor gets the same type and the same PDF, whatever is installed on their computer.

The header and footer of the sign are the official flyer letterhead art, used unaltered.

## Credits

Libre Franklin and Libre Baskerville are by Impallari Type and their project authors (SIL Open Font License 1.1). QR codes are generated with qrcode-generator by Kazuhiko Arase (MIT license). "QR Code" is a registered trademark of DENSO WAVE INCORPORATED.

# hannontan.com

The website of HANNON TAN, Jim Hannon-Tan's design studio, and its first product, Signet 01: a sterling silver signet ring with an NFC chip that signs. Static pages built with Vite and hosted on Vercel.

## Names
- HANNON TAN: the brand, always in capitals.
- Jim Hannon-Tan: the designer, with a hyphen. Company: Jim Hannon-Tan Design Pty Ltd, ABN 79 609 672 184 (in the footers of /1c and /6, and in the project notes PDF linked from /).
- Signet 01: the product. Founding Edition: its first edition, ten numbered rings. Older pages call it Edition 01.

## Publishing
- `main` is production: every push to `main` publishes hannontan.com. Push to `main` only when Jim asks to publish.
- Every other branch gets a Vercel preview. Previews sit behind Vercel login (Deployment Protection), so people without Jim's Vercel account can't open them.
- To check a deploy without Vercel access, read the GitHub commit status: `https://api.github.com/repos/Phygicoil/signvm-website/commits/<sha>/status`.
- `pnpm install`, `pnpm build` (writes `dist/`), `pnpm preview` (serves `dist/`). Preview ignores the `vercel.json` rewrites and redirects, so open `/6.html` or `/1c.html` there.
- `node_modules/` and `dist/` are ignored. Stage files by name.

## Pages
| URL | File | What it is |
| --- | --- | --- |
| / | `index.html` | Home page, one screen, no scrolling (20 Oct 2026). A square photograph centred on the page; everything below hangs from its left edge: "Signet 01", "A ring that signs.", a rule, two short fact columns (Material: 925 sterling silver · Founding Edition: 10 numbered pieces; no price since 3 Nov 2026), Request allocation at the photograph's width, footer ("©2026 · Adelaide, Australia" left, "Monograph PDF" link right, opening /signet-01-monograph.pdf in a new tab). Header: HANNON TAN and an X link (x.com/phygicoil). Geist only. The form is titled "Request allocation" and asks for name, email and an optional message |
| /1b | none | Redirects to / (temporary, so it can come back as its own page) |
| /1c | `1c.html` | The home page from 8 to 9 Oct 2026, hidden from search engines. Its form sends page "hannontan.com/1c" |
| /6 | `6.html` | Copy of branch `6`, live since 8 Oct 2026, hidden from search engines |
| /v1, /v2, /v3 | `v1.html` … `v3.html` | Earlier versions, kept. /v3 is the home page before 8 Oct 2026 |
| /pd, /pitchdeck | `pd/`, `pitchdeck/` | Earlier materials |

- A new page needs an entry in the `vite.config.js` inputs and, for a clean URL, a rewrite in `vercel.json`.
- The monograph PDF is `public/signet-01-monograph.pdf` (5 pages since version 7; version 8, 3 November 2026, is current; its footer carries a version and date, e.g. "Version 8 · 3 November 2026"; bump both on every update; source `monograph-src-v8.html` in Jim's local hannontan-com folder, printed with headless Chrome). Replace the file to update it; keep the name so the link stays the same. The earlier `/signet-01-project-notes.pdf` redirects to it (vercel.json).
- Photos live in `public/images/s01/`: `one.jpg` (hero), `touch.jpg` (the gesture), `cream.jpg` (the object), `portrait.jpg` (designer), `share.jpg` (1200 × 630 share image).
- `LLMS.TXT` is old SIGNVM copy and isn't deployed. Don't use it as a source of facts.

## Branch 6
- Branch `6` holds the response to Jim's brief for a first-edition buyer. Its `index.html` was proposed as the home page. Merging `6` into `main` would replace the current home page, so that's Jim's decision.
- `6.html` on `main` is branch 6's `index.html` with four edits: `<meta name="robots" content="noindex">`; canonical and `og:url` set to `https://www.hannontan.com/6`; the form's `page` field set to `"hannontan.com/6"`; its two Price rows removed. When branch 6 changes and Jim wants /6 updated, copy it across again and reapply the four edits.

## How the pages are built
- Each page is one self-contained HTML file with inline CSS and JS. No framework.
- Since 30 Nov 2026 `index.html` is a holding page reduced to three things, until the photographs are published: dark ground (`#0B0B0B`), HANNON TAN at the top left, one Enquire at the top right, and the ring's face as a twelve-turn spiral drawn as one thin line, sized to fit one screen. The name, "Mark your word." and the footer are in the markup but hidden (Jim: "hide the rest for now"); remove their `hidden` attributes to bring them back. Because the page says nothing else, the enquiry panel carries it (Jim, 10 Dec 2026: clean, minimal, small type, consistent with the presentation `Signet-01_preview2.pdf`): "Signet 01" and the presentation's two opening lines in EB Garamond (the only use of a second font), one small line of facts (sterling silver, ten numbered rings made to the wearer's size, delivery from March 2027), then six one-line rows with small capital labels over hairlines: Name, Email, City, Interest (own one of the ten, see a demonstration, press, gallery/shop/collaboration, following the project), Ring size and First seal ("What would you seal first?"). Only Email is required (Jim). A chosen Interest goes into the email subject; blank answers are sent as "Not given". No price (Jim, 30 Nov 2026), no photograph, no Monograph link (the PDF is still at `/signet-01-monograph.pdf`). Share image `public/images/s01/share-spiral.jpg`. The 19 Nov holding page (spiral with two rows of text) is commit 0a69a55. The previous home page is commit e244bb6; the notes on the home page below describe that one. The working copy is `hannontan-com/index-holding.html`, outside this repository.
- The home page has its own palette and sizes: paper `#F7F5F1`, plate `#EEEAE4`, ink `#000000`, ink-2 `#66625C`, rule `#E4E0D9`; a 30px title (40px from 960px), 15px text, statements at 16px (17px), labels in 11px tracked capitals. The notes below describe the older pages.
- Typeface: the home page uses Geist only (400, 500, 600). Older pages use Instrument Sans. Light only.
- Colours: paper `#FFFFFF`, plate `#EFF0F2` (behind photos), ink `#000000`, ink-2 `#696C72` (labels, captions, notes), rule `#E3E4E7`, line `#8C8F95`.
- Two type sizes:
  - Titles are 32px on desktop and 26px on phones, weight 500, line height 1.12.
  - Everything else is one size, 14px with line height 1.55. /1c uses 13px on desktop. The home page adds 12px for details and notes.
  - Hierarchy comes from weight (400 and 500), from black versus grey, and from space.
  - Form fields are 16px on touch screens so iPhones don't zoom.
- Grid: 12 columns from 960px. Pictures in columns 1 to 7, words in 9 to 12 (1 to 6 and 8 to 12 between 960 and 1279px). On branch 6 the three areas of use are the one band across all twelve columns.
- Parts:
  - A sticky bar with a hairline once scrolled.
  - Fact and spec lists separated by rules.
  - The number register 01 to 10: ten across with a mouse, two rows of five on phones and touch screens.
  - `<details>` rows with + and −.
  - A native `<dialog>` for the enquiry.
- Motion only answers an action (the enquiry opening) and respects `prefers-reduced-motion`.

## Settings at the top of each page's script
- `HELD` (older pages): numbers already reserved, for example `["01", "07"]`. They show struck out. When all ten are held, the button becomes "Join the waitlist".
- `RESERVED` (home page): how many of the ten are reserved. At ten, Enquire becomes "Join the waitlist" and the casting line reads "All ten reserved".
- `FIRST_CASTING_CLOSES`: the casting deadline, in Adelaide time. After it, every element marked `data-casting` switches to its closed wording.
- `FORM_KEY`: the Web3Forms access key. It's public by design, because the browser sends it.
- `DEMO_FILM` (branch 6 and /6 only): the demonstration film. While it's empty, the gesture photograph shows and no player appears. To add the film:
  - Put the file in `public/media/` and set `var DEMO_FILM = "/media/signet-01-demo.mp4";`.
  - Use MP4 (H.264) so it plays on iPhone. A 5:4 frame fills the space on desktop.
  - A `.vtt` file with the same name is picked up as captions.
  - The film plays only when pressed, and the photograph comes back if the file can't load.

## Enquiry form
- Posts JSON to `https://api.web3forms.com/submit` with these fields:
  - `access_key`, `from_name` ("The Signet"), `replyto`, `name`, `email`
  - `subject`: "Signet 01 enquiry", or "Signet 01 enquiry · #07" when a number is chosen (older pages)
  - `message`; older pages also send `number` and `functions` (joined with "; " on branch 6, ", " on /1c)
  - `page`: "hannontan.com", "hannontan.com/1c" or "hannontan.com/6"
- The home page requires name and email. Older pages require only the email.
- Links to `#enquire` open the form. On older pages `#enquire-07` also chooses that number.
- Never send a real enquiry while testing. Intercept `api.web3forms.com` (for example with Playwright's `page.route`) and answer it locally.

## Copy rules
- No em dashes. No "not X but Y" constructions.
- Cut hard: no repetition, filler or vagueness. Short, plain sentences.
- Never describe Adelaide as slow.
- British spelling: authorise, centre, colour.
- Claims stay honest. Add no promises the product can't back, such as lifetime support, upgrades, investment value or working with every phone, door or system.
- Prices, edition terms and readiness labels are Jim's to decide. Publish deposit or reservation terms only after he confirms them.
- The Founding Edition price is US$10,000. Jim took it off the home page and the monograph on 3 Nov 2026. /1c, /6 and branch 6 show none.

## Product facts on the site
- Signet 01, reference S01.AG. 925 sterling silver. A 12-turn labyrinth antenna. Arx HaLo secure element; its key is made on the chip and can't be exported. Passive NFC, with no battery.
- Founding Edition: ten individually numbered rings in 925 sterling silver, US$10,000 each. First casting closes 15 December 2026. Delivery from Q1 2027. Older pages still show Edition 01 with a 30 November casting and no price.
- Sealing a written message: touch the ring to the phone to seal a message; whoever receives it can confirm it came from the owner, unaltered.
- Further applications (authorising AI actions, blockchain transactions) are described on the home page only as "in development".
- Works with iPhone and Android phones with NFC. Each function needs compatible software.
- Provenance is recorded on LUKSO, in the owner's Universal Profile. Studio servicing can renew the electronics and refinish the silver.

## Readiness labels (branch 6 and /6)
- In development:
  - Approve a protected action (Request Seal SDK)
  - Approve a transaction (Safe multisig on Ethereum)
  - Carry your membership (Request Seal SDK)
  - Build with Signet (the SDK itself)
- Available for events: Unlock access, through LUKSO proof of presence (Jim, 8 Oct 2026). Digital spaces and physical entrances are still to confirm.
- Availability to confirm, waiting on Jim:
  - Sign a text, image or document
  - Mint a moment
  - Delegate to a person
  - Set an AI mandate
  - Manage agent permissions
- A missing label never means "available now". Change a label only when Jim confirms it.
- Each label appears in two places, the applications list and the enquiry form's options. Change both.

## Open
- Readiness labels still to confirm (above).
- No written answers yet for setup after delivery, loss or theft, chip failure, what happens if the software stops, or the ring's public key being readable from a quick tap. Keep these off the page until they exist.
- Finished photography and the real demonstration film are still to come.

## Checking a change
- `pnpm build` passes.
- Look at 1440, 1100, 390 and 320px wide: no sideways scrolling, every image loads, no console errors.
- Keyboard:
  - Disclosures open with Enter and Space.
  - The dialog takes focus; Escape closes it and returns focus to the button that opened it.
  - The page doesn't scroll behind the open dialog.
- Form messages, with the endpoint intercepted: missing email, sending, sent (the form clears), rejected, no connection.

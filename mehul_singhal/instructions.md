# mehul_singhal: Nebula Online Gaming Website Front End Build

**Category:** Web Development

---

## Context

Nebula is a new browser arcade platform. Nebula needs a public website where a visitor opens a page and plays a short HTML5 game inside the browser with no download step and no install step. The site is laid out like a game portal: a fixed left sidebar holds the navigation, and the main area stacks horizontal rows of games by theme. This milestone covers the front end only, built as a static site with no server behind it.

This milestone delivers a static front end that runs by opening a file in a current desktop browser, runs in a current mobile browser, and also runs from a free static host. The deployment target is the web. Back end work, account work, and payment work are out of scope for this milestone.

---

## Project Information

| Field | Details |
|---|---|
| Project ID | mehul_singhal |
| Category | Web Development |
| Project Type | Browser Arcade Front End |
| Client / Brand | Nebula |
| Platform / Medium | Static web, HTML5 with CSS3 with ES6 JavaScript, desktop browser plus mobile browser |
| Deliverable Type | .zip archive plus a live URL |
| Primary Goal | Ship 4 linked pages with a left sidebar, 5 game rows on the home page, and 3 working HTML5 games. |

---

## Main Goal

Deliver a static responsive front end of 4 linked pages where a fixed left sidebar holds the navigation, the home page stacks 5 horizontal game rows, a catalogue page shows a grid of 30 game cards, a game page loads a working game into a stage, and 3 of the games play a working HTML5 game.

1. A home page with a left sidebar and 5 horizontal game rows.
2. A catalogue page with a grid of 30 game cards and a client filter.
3. A game page that loads a working game into a stage for 3 of the games.
4. An about page that describes Nebula.

---

## About Nebula

Nebula is a one person browser arcade founded by Yuki Tanaka. Nebula has no existing website, no logo file, and no color palette before this milestone. This brief defines the palette, the typography, and the sidebar layout that the build establishes.

**Brand identity:** dark neon interface, magenta primary accent #FF2D87, lime secondary accent #C2F542.

---

## Requirements

The worker builds a static front end of 4 HTML pages that share a left sidebar and a top bar, stack the home page into 5 game rows, and load 3 working games into a game stage.

### Core Functionality

1. The site contains exactly 4 HTML pages at the archive root: index.html, catalog.html, player.html, studio.html.
2. The left sidebar appears on all 4 pages. The top bar appears on all 4 pages.
3. The home page stacks exactly 5 horizontal game rows.
4. The catalogue page shows a grid of 30 game cards and filters them by category on the client with no page reload.
5. The game page loads a working game into a stage for 3 of the games.
6. The remaining 27 games load the game stage with the message This game is not live yet.

### Stack

- The site uses HTML5, CSS3, and JavaScript at the ES6 level.
- The site uses no back end, no database, and no server side code.
- The site uses no paid library. Any third party game code carries an MIT license.

### Left Sidebar

Present on all 4 pages.

- The sidebar width is 240px at a viewport width of 1440px.
- The sidebar collapses behind a menu toggle at a viewport width of 360px.
- The sidebar background color is #1F1B2E.
- The sidebar shows the text logo Nebula at the top at font size 24px in color #FF2D87.
- The sidebar shows 3 navigation links labelled Home, New, Popular.
- The sidebar lists 8 category links labelled Action, Arcade, Puzzle, Racing, Sports, Card, Word, Io.
- The sidebar shows the copyright line © 2026 Nebula Games at the bottom.

### Top Bar

Present on all 4 pages.

- The top bar height is 68px at a viewport width of 1440px.
- The top bar height is 56px at a viewport width of 360px.
- The top bar shows a search input at the center at width 480px at a viewport width of 1440px with placeholder text Search 200 games.
- The top bar shows a button labelled Surprise me at the right at height 40px, background #FF2D87, text color #14141F, corner radius 8px, that links to player.html.
- The top bar background color is #1F1B2E.
- The top bar stays fixed to the top of the viewport during scroll.

### Game Card

Used in the home page rows, the catalogue grid, the more games rail.

- Each card shows a cover image at a 2:3 portrait aspect ratio at the top.
- Each card shows the game title below the cover at font size 14px.
- Each card background color is #1F1B2E.
- Each card corner radius is 10px.
- On pointer hover the card shows a 2px solid outline in color #FF2D87.
- Each card links to player.html.

### Home Page (index.html)

- The home page stacks exactly 5 game rows.
- Each game row shows a heading at font size 20px with a See all link at the right.
- The 5 row headings read Trending now, New releases, Action, Puzzle, Racing.
- Each game row holds a rail of exactly 8 game cards.
- Each rail scrolls sideways when the cards overflow the viewport width.

### Catalogue Page (catalog.html)

- The catalogue page shows the left sidebar and the top bar.
- The catalogue grid shows the full set of 30 game cards before any filter is applied.
- Selecting a category in the sidebar filters the grid on the client with no page reload.
- A sort control offers 3 named values labelled Popular, A to Z, Newest.

### Game Page (player.html)

- A game stage sits in the content area at width 960px at a viewport width of 1440px.
- The game stage height is 540px at a viewport width of 1440px.
- The game stage scales to 100 percent of its container width at a viewport width of 360px.
- A game title sits below the stage at font size 26px.
- A description paragraph sits below the game title.
- A Play fullscreen button sits below the description at height 40px that expands the game stage to the viewport.
- A more games rail sits below the description with 8 game cards.

### Playable Games

Exactly 3 of the 30 games load a working game into the game stage on player.html.

- The Brick Breaker game runs in the stage to a game over state.
- The Sky Flap game runs in the stage to a game over state.
- The Minesweeper game runs in the stage to a win state.
- The remaining 27 games load the game stage with the message This game is not live yet.

### Responsiveness

- The site uses 3 breakpoints: a mobile range below 720px, a tablet range from 720px to 1079px, a desktop range at 1080px upward.
- No page shows a page level horizontal scrollbar at a viewport width of 320px.
- Each interactive control has a tap target of at least 40px by 40px at a viewport width of 360px.

### Accessibility

- Every image element carries an alt attribute.
- Every interactive control is reachable through the Tab key in reading order.
- Body text against the base background measures a contrast ratio of at least 4.5 to 1.

### Performance

- Each page loads with a total image weight of at most 1.8 MB.
- Each cover image file is at most 300px wide.

> Rule for this section: every requirement above is testable against a fixed value. The palette, the pixel sizes, the counts, and the file names are the source of truth for the rubric.

---

## Visual & Technical Specs

### Dimensions / Sizing

- **Sidebar width:** 240px at a viewport width of 1440px.
- **Top bar height:** 68px at a viewport width of 1440px, 56px at a viewport width of 360px.
- **Search input width:** 480px at a viewport width of 1440px.
- **Surprise me button height:** 40px.
- **Row heading:** 20px.
- **Game card cover:** 2:3 portrait aspect ratio.
- **Game card corner radius:** 10px.
- **Cards per home row:** 8.
- **Catalogue grid:** 30 game cards.
- **Game stage:** 960px wide by 540px tall at a viewport width of 1440px.
- **Play fullscreen button height:** 40px.
- **More games rail:** 8 cards.
- **Cover image maximum width:** 300px.
- **Tap target minimum:** 40px by 40px at a viewport width of 360px.

### Typography

| Usage | Font | Notes |
|---|---|---|
| Headings | Space Grotesk weight 700 | |
| Body | DM Sans weight 400 | Body base font size 15px, line height 1.55 |

### Colors

| Purpose | Color name | Hex |
|---|---|---|
| Base background | Base | `#14141F` |
| Surface background | Surface | `#1F1B2E` |
| Primary accent | Magenta | `#FF2D87` |
| Secondary accent | Lime | `#C2F542` |
| Primary text | Light | `#F4F2FB` |
| Muted text | Grey | `#9C95B8` |

**Color rules:**
1. Every background value and every accent value on every page is one of these 6 hex values.
2. No seventh background value or accent value appears anywhere.

---

## Technical Requirements

- **Engine / Framework:** none, the site uses vanilla HTML5, CSS3, and JavaScript.
- **Language:** HTML5, CSS3, JavaScript at the ES6 level.
- **Platform / Target:** static web, a current desktop browser, a current mobile browser, responsive from a 320px width upward.
- **Render Pipeline:** n/a
- **Storage:** no server, no database, no server side code.
- **Layout method:** a fixed left sidebar holds the navigation while the content area scrolls.
- **Code quality:** code carries comments and sits in named folders for HTML, CSS, JavaScript, assets.

### Allowed Tech Stack
1. HTML5 for markup.
2. CSS3 for styling.
3. JavaScript at the ES6 level for behavior.
4. Third party game code that carries an MIT license.

### Not Allowed
- Paid library.
- Back end, database, or server side code.
- Authentication or visitor accounts.

---

## Design Direction

**Do:**
- Use only the 6 named hex values for every background and every accent.
- Keep the base background at #14141F across the 4 pages.
- Apply #FF2D87 as the primary accent. Apply #C2F542 as the secondary accent.
- Keep the left sidebar fixed while the content area scrolls.

**Do not:**
- Introduce a seventh background value or accent value.
- Replace the named fonts Space Grotesk or DM Sans with other fonts.
- Move the navigation into a top row instead of the left sidebar.

---

## Reference Materials

| Asset | File |
|---|---|
| Home page mockup | `reference_image.png` |
| Placeholder covers | `assets/` placeholder image set |

**How to use these references:** Match the sidebar layout, the row layout, the palette, and the typography shown in reference_image.png. The mockup shows a representative window of the home rows. The counts in this brief govern the build. Use the bundled placeholder covers for the game cards. Where a placeholder image is wider than 300px, scale it down to meet the cover width limit.

---

## Deliverables

| # | Item | Format | Notes |
|---|---|---|---|
| 1 | Source archive | `.zip` | Named nebula_site.zip, holds every HTML file, every CSS file, every JavaScript file, every image asset |
| 2 | The 4 HTML pages | `.html` | index.html, catalog.html, player.html, studio.html at the archive root |
| 3 | The 3 working games | wired into player.html | Brick Breaker, Sky Flap, Minesweeper |
| 4 | README | `.md` | Lists the local run steps, the 3 playable game names, the live URL |
| 5 | Live URL | URL | Serves the site from a free static host such as GitHub Pages, Netlify, Vercel |

### File Naming Convention

The 4 HTML pages use the exact names index.html, catalog.html, player.html, studio.html. The source archive uses the exact name nebula_site.zip. The setup file uses the exact name README.md. Asset file names and script file names use lowercase letters with hyphens between words and no spaces.

```
lowercase-with-hyphens.ext
```

Rules:
- Use lowercase letters.
- Use a hyphen between words.
- No spaces.

### Folder Structure

```
nebula_site/
  index.html
  catalog.html
  player.html
  studio.html
  css/
  js/
  assets/
  README.md
```

---

## Build / Export Specifications

- **Build:** a .zip archive named nebula_site.zip that holds every HTML file, every CSS file, every JavaScript file, every image asset.
- **Source files:** the HTML, the CSS, and the JavaScript sit inside the archive in named folders for HTML, CSS, JavaScript, assets.
- **Live deployment:** 1 live URL that serves all 4 pages from a free static host such as GitHub Pages, Netlify, Vercel.

---

## Scope Boundaries

### DO
- Build a static front end of 4 linked pages.
- Wire the 3 named games Brick Breaker, Sky Flap, Minesweeper into player.html.
- Use the bundled placeholder covers for the 30 game cards.

### DO NOT
- No visitor account, no login flow, no sign up flow.
- No back end, no database, no server side code.
- No payment flow, no in app purchase, no checkout.
- No game build beyond the 3 named games Brick Breaker, Sky Flap, Minesweeper.
- No native mobile application for any app store.
- No multiplayer feature, no network play, no leaderboard server.
- No content management system, no admin panel.
- No advertising script, no tracking script.
- No page beyond the 4 named pages.
- No original artwork commission. Covers use the placeholder image set bundled in the assets folder.

---

## Tool Requirements

- **Required tools:** the task is tool agnostic. The worker uses any code editor.
- **Runtime:** a current desktop browser. A current mobile browser.
- **Forbidden:** paid library.

---

## Quality Control / Pre-Submission Checklist

Before submitting, confirm all of the following:

1. [ ] The sidebar logo text reads Nebula.
2. [ ] The sidebar copyright line reads © 2026 Nebula Games.
3. [ ] Every background value on every page is one of the 6 named hex values.
4. [ ] Every accent value on every page is one of the 6 named hex values.
5. [ ] The 4 pages use the exact names index.html, catalog.html, player.html, studio.html at the archive root.
6. [ ] The home page stacks 5 game rows with 8 cards in each rail.
7. [ ] No errors appear in the browser console on any of the 4 pages.
8. [ ] No page shows a page level horizontal scrollbar at a viewport width of 320px.

---

## Acceptance Checklist

The delivery is complete only if every item passes.

1. [ ] All 4 pages open in a current desktop browser with 0 errors in the browser console.
2. [ ] The 3 named games each reach their end state during play.
3. [ ] No page shows a page level horizontal scrollbar at a viewport width of 320px.
4. [ ] Every background value and every accent value on every page is one of the 6 named hex values.
5. [ ] The live URL serves all 4 pages.

---

## Evaluation Criteria

The project will be evaluated against the following points:

- Every background value and every accent value is one of the 6 named hex values.
- The home page stacks exactly 5 game rows.
- Each game card cover uses a 2:3 portrait aspect ratio.
- The Brick Breaker game reaches a game over state. The Sky Flap game reaches a game over state. The Minesweeper game reaches a win state.
- No page shows a page level horizontal scrollbar at a viewport width of 320px.
- Every image element carries an alt attribute.

---

## Developer's Choices

| Decision | Accepted Options |
|---|---|
| Brick Breaker game source | An MIT licensed implementation the worker writes or adapts |
| Sky Flap game source | An MIT licensed implementation the worker writes or adapts |
| Minesweeper game source | An MIT licensed implementation the worker writes or adapts |
| Which games fill each row | Worker judgement across the 30 games |
| Placeholder cover images | Any bundled placeholder set within the 300px width limit |

---

## Delivery Terms

- **Revisions included:** 3 rounds of revisions.
- **Allowed revision types:** layout values, palette values, font values, game wiring.
- **What does not count as a revision:** a full redesign, an expansion of scope beyond this brief.
- **Delivery method:** a .zip archive named nebula_site.zip plus a live URL on a free static host.

---

## Final Goal

Success is a static front end that a visitor opens in a current browser, where a fixed left sidebar holds the navigation, the home page stacks 5 game rows of cards, the catalogue page shows a grid of 30 cards filtered by category on the client, the game page opens from any card, and the Brick Breaker game, the Sky Flap game, or the Minesweeper game plays to its end state. The site shows no console error on any of the 4 pages, shows no page level horizontal scrollbar at a 320px width, and uses only the 6 named hex values for every background and every accent. The visitor reaches the same site from a live URL on a free static host.

# Running Utilities

Two tools for runners on one page: plan your weekly mileage, and work out lap splits for a goal time.

**[Open Running Utilities](https://pierceseigne.com/running-utilities/)**

<img src=".github/images/weekly-mileage.png" alt="Running Utilities with the Weekly Mileage Planner tab open" width="700">

- **[Weekly Mileage Planner](https://github.com/pseigne/weekly-mileage-planner):** set a weekly goal and spread the remaining miles across your open days
- **[Track Split Calculator](https://github.com/pseigne/track-split-calculator):** get even-pace splits for any distance on a 200m, 400m, or custom track

## How it works

Each tool keeps its original HTML, CSS, JavaScript, colors, layout, controls, and calculation behavior. A small tab bar switches between independent iframe pages, preserving their inputs while the page remains open. The original mileage planner retains its own theme toggle. Hash links (`#weekly-mileage` and `#track-splits`) support direct links and browser history. The tab page retargets the original footer links so the portfolio link opens at the top level and GitHub opens in a new tab, without editing the archived files.

The original projects' source files are copied without modification into `public/weekly-mileage` and `public/track-splits`. `original-sources.json` records their original commits and SHA-256 checksums; tests verify those files remain unchanged. Chart.js and Font Awesome load from the original CDN URLs. The local Chart.js dependency is only used to make browser tests independent of CDN availability.

## Development

Use Node 22.12+ (Node 24 recommended).

```sh
npm ci
npm run dev
npm test
npx playwright install chromium
npm run test:browser
npm run build
npm run preview
```

Vite serves and builds under `/running-utilities/`.

## Publishing

Pushes to `main` run source-integrity and browser tests, then build and publish to `https://pseigne.github.io/running-utilities/` through GitHub Actions.

The portfolio deployment includes this public repository's built files under `/running-utilities/` on `pierceseigne.com`. It checks for new commits once daily at 06:07 UTC and deploys when needed. A manual run of the portfolio deployment publishes immediately. This project does not set its own CNAME or change the portfolio domain.

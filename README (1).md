# Villa Operations

Internal ops dashboard for Villa Pietro and Villa Luisa.

## What's inside

Single-page app with 4 tabs:

- **Pietro** — walkthrough notes & punch list for Villa Pietro
- **Luisa** — walkthrough notes & punch list for Villa Luisa
- **Schedule** — recurring maintenance tasks (monthly / quarterly / biannual / annual) for both villas
- **Check-in** — pre-arrival checklist organized by staff role (Housekeeping, Grounds & Pool, UTV & Maintenance, Concierge)

Each tab has its own theme color so it's easy to tell at a glance which doc you're in:

- Pietro → warm brown
- Luisa → deep teal
- Schedule → charcoal
- Check-in → terracotta

## How data is stored

All data lives in your browser via `localStorage`. Nothing is sent to any server. This means:

- Your data persists between visits on the same device + browser
- It does **not** sync across devices (open it on phone vs laptop = two separate datasets)
- Clearing browser data wipes everything — use the **CSV** button regularly to back up

To migrate or backup, every tab has a **CSV** download button in its footer.

## Tech

- Single `index.html` — no build step
- React 18 (via CDN)
- Tailwind CSS (Play CDN, JIT)
- Babel Standalone for JSX in browser

## Deploy to Netlify

### Option A: drag & drop

1. Visit [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag this folder onto the page
3. Done — you'll get a live URL in seconds

### Option B: from GitHub

1. Push this repo to GitHub
2. In Netlify: **Add new site → Import from Git → pick the repo**
3. Build settings:
   - **Build command:** *(leave empty)*
   - **Publish directory:** `.` (or wherever `index.html` lives)
4. Deploy

### Custom domain

Once deployed, point a subdomain (e.g. `ops.fullyo.io`) at the Netlify site via DNS.

## Performance notes

The Babel-in-browser approach trades a small first-load delay (~1s on slow connections) for zero build complexity. For an internal team tool this is the right tradeoff. If you want to optimize later, swap to a Vite build with the same code structure.

## Adding to the home screen

On iPhone / iPad, open the deployed site in Safari → Share → Add to Home Screen. It'll behave like a native app for quick access during property walkthroughs.

# Solana Long Tail Explorer

**Everyone knows SOL. The interesting stuff lives in the long tail.**

A consumer web app for discovering Solana-ecosystem tokens beyond the majors —
browse hundreds of ecosystem coins, spot *hidden gems* (small market cap + real
momentum), inspect any token in detail, and keep a personal watchlist. Built for
the Superteam Earn **Long Tail** hackathon, Consumer Apps track (CoinGecko data).

![Home](screenshots/01-home.png)

## Why

Solana has thousands of tokens, but consumer discovery tools mostly surface the
same top 10. Ordinary users have no friendly way to answer: *"What's actually
moving in the Solana ecosystem right now, and what's small but waking up?"*
Long Tail Explorer answers that in one screen, with no wallet, no sign-up, and
no jargon wall.

## Features

- **Live ecosystem board** — top 100 Solana-ecosystem tokens by market cap,
  price, 24h / 7d change, volume, market-cap rank, 7-day sparkline per token.
- **💎 Hidden gems filter** — market cap under $500M, positive 7-day *and* 24h
  momentum, stablecoins excluded. One tap from "everything" to "small + moving".
- **Top gainers view, search, sorting** (market cap / 24h / 7d / volume / name),
  and a **hide-stablecoins** toggle (on by default — stablecoins dominate the
  category by cap and bury the long tail).
- **Token detail panel** — big 7-day chart, market cap, volume, ATH and distance
  from ATH, circulating supply, project description, and the token's **Solana
  contract address** with a Solscan link for on-chain verification.
- **Watchlist** — star any token; persisted in `localStorage`, no account needed.
- **Honest data states** — live data is badged "Live · CoinGecko"; if the API is
  unreachable or rate-limited, the app falls back to a bundled snapshot and
  badges it "Sample data · captured \<time\>" with a toast explaining why.
- Loading skeletons, empty states, responsive dark UI, keyboard-accessible cards.

## CoinGecko API usage (primary data source)

All market data comes from the CoinGecko API v3:

| Endpoint | Used for |
|---|---|
| `GET /api/v3/coins/markets?vs_currency=usd&category=solana-ecosystem&order=market_cap_desc&per_page=100&page=1&sparkline=true&price_change_percentage=24h,7d` | The whole board: prices, market caps, ranks, volumes, 24h/7d changes, 7-day sparklines |
| `GET /api/v3/coins/{id}?localization=false&tickers=false&market_data=false&community_data=false&developer_data=false` | Detail panel: Solana platform contract address (`platforms.solana`), project description |

- **API key**: optional. The app works on public endpoints; a free CoinGecko
  Demo key can be pasted into the in-app ⚙ settings, is stored only in the
  visitor's `localStorage`, and is sent as the `x-cg-demo-api-key` header for
  higher rate limits. No key is hardcoded anywhere.
- **Fallback**: `sample-data.js` is a real snapshot of the same markets endpoint
  (captured at build time, timestamped in-file). It is used only when the live
  fetch fails, and the UI says so.
- **On-chain link**: contract addresses come from CoinGecko's platform data and
  deep-link to Solscan, so users can verify the real Solana token on-chain.

## Architecture

Deliberately boring and robust — a consumer app should just open:

```
index.html       Single-page app: markup + CSS + vanilla JS (no build step)
sample-data.js   Bundled CoinGecko snapshot for offline/rate-limit fallback
screenshots/     Product screenshots
```

- No framework, no bundler, no backend: works from `file://`, GitHub Pages,
  Vercel, Netlify, IPFS — any static host.
- State (watchlist, API key) lives in `localStorage`; charts are hand-drawn
  canvas sparklines (zero chart-library weight).
- All rendering is client-side from the CoinGecko response; search/filter/sort
  are instant because the 100-token dataset is already local.

## Run / deploy

```bash
# locally
python3 -m http.server 8000   # then open http://localhost:8000
# or simply open index.html in a browser
```

Deploy: push this folder to GitHub and enable GitHub Pages, or drag it into
Vercel/Netlify. No environment variables needed; visitors may add their own
CoinGecko demo key in-app.

## Demo video script (≤ 3 min)

1. **0:00–0:20 — Hook.** "Everyone knows SOL. But Solana's ecosystem has
   hundreds of tokens you've never seen. This is Long Tail Explorer." Show the
   live board scrolling.
2. **0:20–0:50 — The problem.** Toggle "Hide stablecoins" off/on: "By market
   cap, the category is mostly stablecoins. One toggle and the actual long tail
   appears." Search a token, sort by 7d gain.
3. **0:50–1:30 — Hidden gems.** Tap 💎 Hidden gems: "Small caps, under $500M,
   already moving this week and today." Open one gem's detail panel — chart,
   ATH distance, contract address, click through to Solscan: "Real token,
   verifiable on-chain."
4. **1:30–2:10 — Watchlist + data honesty.** Star two tokens, open Watchlist.
   Point at the "Live · CoinGecko" badge; show the API-key settings: "Powered
   by CoinGecko's markets API with the solana-ecosystem category; bring your
   own free demo key for higher limits. Offline? It falls back to a snapshot
   and tells you."
5. **2:10–2:40 — Close.** Refresh for live prices. "No wallet, no sign-up —
   just discover the long tail." End card with live URL + GitHub repo.

## Roadmap

- Price alerts for watchlist tokens; "new listings" feed for fresh Solana tokens
- Liquidity/DEX volume from CoinGecko on-chain endpoints; holder counts
- Shareable watchlist links; PWA install

## Disclaimer

Market data by [CoinGecko](https://www.coingecko.com). This is a discovery
tool, not financial advice. Always do your own research.

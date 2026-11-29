<div align="center">

# Dropship Tycoon

**A dropshipping simulator where the metrics behave like the real thing.**

You're 22, broke and working shifts at McDoodle's. Find a product, build the page, make the ads, buy the traffic and read the numbers.<br>
Then decide when to scale, when to kill and when to quit the day job. Free in the browser, no account.

[**Play now →**](https://neomorrison.github.io/dropship-tycoon/) &nbsp;·&nbsp; [How to play](#how-to-play) &nbsp;·&nbsp; [How it works](#how-it-works) &nbsp;·&nbsp; [Run locally](#run-locally)

[![Play](https://img.shields.io/badge/play-in%20browser-2ea44f?style=flat-square)](https://neomorrison.github.io/dropship-tycoon/)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
![React](https://img.shields.io/badge/React-19-61dafb?style=flat-square&logo=react&logoColor=white)
![three.js](https://img.shields.io/badge/three.js-r186-000?style=flat-square&logo=threedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178c6?style=flat-square&logo=typescript&logoColor=white)
[![Stars](https://img.shields.io/github/stars/neomorrison/dropship-tycoon?style=flat-square)](https://github.com/neomorrison/dropship-tycoon/stargazers)

<br>

<a href="https://neomorrison.github.io/dropship-tycoon/"><img src="docs/screenshot.jpg" alt="Dropship Tycoon title screen: a 3D city block with a fast food restaurant" width="100%"></a>

</div>

## Why

Most business games abstract the business into one "quality" number. Dropship Tycoon runs the actual funnel: CPM, link CTR, hook and hold rate, landing page views, add to cart, conversion rate, payouts, refunds and chargebacks, with the benchmarks written down in [docs/BENCHMARKS.md](docs/BENCHMARKS.md). The common beginner mistakes (copying the supplier title, a 2x markup, one creative, 5x budget jumps, ignoring ad fatigue, promising fast shipping you can't deliver) cost you the way they would in real life. Someone who knows e-commerce should win far more often than someone clicking at random, and the balance bots check that.

Good for anyone curious about how paid social and online stores really work, without spending real money to find out.

## Features

- **An in-game computer with 14 sites.** A store admin modelled on a real one (Shopifly), two ads managers (Fadbook, TikTak), a supplier marketplace, an ad spy tool, a creator marketplace, your storefront, a bank, email, a gear shop, apartment listings, freelancers, a metrics academy and the McDoodle's crew portal.
- **A page grader.** Title, description, media, price, compare-at, reviews, trust, offer, urgency, speed, mobile, shipping honesty, FAQ, design and variants are scored with player-facing tips.
- **Creatives that matter.** Film yourself, edit supplier footage, hire UGC creators or an agency. Format, hook, angle and beat order are scored against the product.
- **Media buying.** Campaigns, ad sets and ads with broad, interest, lookalike and retargeting audiences, a learning phase that resets on big budget changes, frequency fatigue, account bans and appeals.
- **Honest attribution.** Platforms over-report purchases and conversions trickle in over the next two days, so the dashboard and the bank don't always agree.
- **Life pressure.** Energy, hunger and mood on a 24-hour clock. Shifts pay the bills but eat your time. Rent is due on the 1st. Burnout is real.
- **Growth.** Skills, gear, staff (VAs, UGC creators, media buyers, designers, copywriters, an ops manager), bulk inventory and private label. Move from your parents' basement to a penthouse.
- **A live 3D world.** Your place and McDoodle's are three.js dioramas with a create-a-sim look editor. Without WebGL the game falls back to painted rooms.
- **Three difficulties.** Chill, Normal and Realistic change costs, noise, ban risk, payout holds and chargebacks.

## How to play

1. **Research.** Browse the supplier marketplace and spy on winning ads. Look for perceived value well above cost, rising trends and low saturation.
2. **Build the page.** Write your own title and description, price around perceived value, add reviews, policies and an FAQ. Watch the grade.
3. **Make creatives.** Order a sample and film it, or commission creators. Match the hook and angle to the product.
4. **Launch ads.** Start small on Fadbook or TikTak. Kill ads that spend twice your break-even CPA without a sale, scale winners about 20% a day, refresh creatives when frequency climbs.
5. **Run the business.** Answer tickets, fight chargebacks, watch cash flow (ads bill before payouts land), and quit McDoodle's when the store can carry you.

The 3D rooms: drag to spin, scroll to zoom, Q / E to rotate, click the floor to walk, click yourself to see your needs. Saves live in your browser, with export and import.

## How it works

**An hourly simulation.** The engine advances one in-game hour per tick (1.25 s at 1x). Each hour, ad sets spend against an hourly traffic curve, delivery turns spend into impressions, clicks and landing page views, and those become traffic packets that the store converts into orders. At midnight a day rollover runs the market, ads, store, finance, life, staff and events in a fixed order. All randomness comes from a seeded RNG stored in the save.

**Ad delivery.** CPM is built from a base rate times month, weekday, Black Friday, audience type, geo, creative engagement, how hard the ad set is being scaled, learning state and account quality. Reach follows a saturation curve over the audience size, and fatigue falls off with rolling 7-day frequency. Link CTR scales with creative power, audience fit and fatigue.

**Conversion.** Each traffic packet converts at a base rate times product appeal, price against perceived value, absolute price (high tickets need trust), the page grade, load time, traffic intent, message match between the ad and the page, shipping and payment options, season and noise. Purchases are drawn from a binomial over sessions.

**Money that moves like money.** Supplier orders are charged at checkout, store payouts arrive days later (with holds on sudden spikes), ad accounts bill at thresholds, and chargebacks land 10 to 40 days after the order. It's possible to be profitable on paper and still miss rent.

**Balance bots.** `npm run smoke` runs scripted players through 150 in-game days on any seed and difficulty. A novice bot (supplier copy, 2x markup, one creative, doubles budget after any sale) should lose money in most runs; an expert bot should be profitable within 30 to 45 days on Normal.

**3D.** Rooms, props and the character are built by headless Blender scripts in `blender/` and exported to GLB. See [docs/3D.md](docs/3D.md) for the asset contract.

## Run locally

```bash
git clone https://github.com/neomorrison/dropship-tycoon.git
cd dropship-tycoon
npm install
npm run dev        # http://localhost:5317
```

```bash
npm test           # vitest
npm run build      # typecheck + static build in dist/
npm run smoke      # headless balance run (npm run smoke -- --seeds 20 --difficulty all)
```

Pushes to `main` build and deploy to GitHub Pages.

## Project structure

```
src/
  core/         state contract, store, engine loop, RNG, money, time, saves
  sim/          ads/ store/ market/ life/ finance/ events/ (pure simulation)
  data/         products, benchmarks, creative taxonomy, apps, themes, gear
  ui/shell/     title, HUD, rooms, in-game computer, 3D scene director
  ui/kit/       store admin design system, ads manager tables, phone, charts
  ui/sites/     one folder per in-game website
  three/        three.js runtime for the Blender-built rooms
blender/        headless Blender builds for rooms, props, character
scripts/        balance smoke test, end-to-end screenshot runs
docs/           BENCHMARKS.md, 3D.md, ART.md
SPEC.md         full game and engineering spec
```

## Sibling game

[Hustle Tycoon](https://github.com/neomorrison/hustle-tycoon) is the arcade cousin: Game Dev Tycoon style launches with focus sliders and review scores instead of hour-by-hour media buying. It shares the 3D rooms and art from this repo.

## Contributing

Ideas and pull requests are welcome. Good first additions: new products in `src/data/products.ts`, new creative hooks or angles, new store apps or themes, new random events, or another in-game site. Run `npm test` and `npm run smoke -- --seeds 20` before opening a PR so balance stays on target. For anything big, open an issue first.

If Dropship Tycoon taught you something about ROAS, a ⭐ helps other people find it.

## Disclaimer

Dropship Tycoon is a game. Every brand in it is a parody name, and it is not affiliated with, endorsed by or sponsored by Shopify, Meta, TikTok, AliExpress, McDonald's or any other company it references. The numbers are a simulation based on public benchmarks, not financial or business advice.

## License

[MIT](LICENSE)

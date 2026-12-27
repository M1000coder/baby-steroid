# 🍼 Baby Steroid

**Feeds, nappies and first-year costs counted calmly.**

Built for new and expecting parents: twelve calculators with real, standard formulas and live results, favourites, copyable summaries and JSON import/export — plus a local **Feeds & care log** board to track the real thing. One file, entirely in your browser: the number you need now, without another account or subscription.

![Baby Steroid](assets/hero.svg)

## Proof it calculates, not decorates

Every tool is a named formula over the fields you see — no hidden constants, no invented scores. With the starting values:

- Milk per feed: Baby weight (kg) = 5.2, Target milk (ml/kg/day) = 150, Feeds per day = 8 → **97.50 ml/feed**
- Daily milk total: Milk per feed (ml) = 98, Feeds per day = 8 → **784.00 ml/day**
- Formula tins per month: Daily milk (ml) = 780, Days = 30, Powder per 100ml (g) = 13, Tin size (g) = 800 → **3.80 tins/month**

The test suite re-runs all 12 formulas, checks each result is finite and moves when its inputs move, and verifies the app has no external requests:

```bash
node tests/test.js
```

## Try it in 30 seconds

Open `index.html`, or use the live page: https://m1000coder.github.io/baby-steroid/

Pick a tool, type your numbers, read the result. Add entries to the Feeds & care log board; everything is remembered on this device only, and Export JSON backs it up.

## The 12 tools

- **Milk per feed** (ml/feed)
- **Daily milk total** (ml/day)
- **Formula tins per month** (tins/month)
- **Nappy cost per month** (€/month)
- **Wipes packs per month** (packs/month)
- **Total sleep in 24h** (hours)
- **Awake time per day** (hours)
- **Weight gain per day** (g/day)
- **Average feed interval** (hours)
- **Childcare cost per month** (€/month)
- **First-year budget** (€)
- **Room temperature gap** (°C from target)

## Honest limits

- Planning estimates only, not medical advice. Feeding, growth and sleep needs vary by baby; follow your midwife, paediatrician or health visitor, and seek care promptly for feeding refusal, fever in a newborn, dehydration signs or poor weight gain.
- Local-first means no shared multi-user sync and no automatic reminders; export JSON to back up or move your board.
- Nothing is uploaded: no tracking, works offline after first load.

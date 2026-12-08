# Anurag.md — Teammate Role Brief

> **Teammate:** Anurag  
> **Project:** White Elephant Markets (SolSnatch)  
> **Event:** Solana Blitz v11 + CoinGecko Long Tail Hackathon  
> **Focus Areas:** Idea Validation · UI / UX · Project Promotion

---

## Role Summary

Anurag owns the **player-facing clarity, visual quality, and go-to-market story** of White Elephant Markets. While engineering ships MagicBlock ER/PER/VRF and real Devnet settlement, Anurag makes sure the product is instantly understandable, looks judge-ready, and gets seen by the right audience before and during the hackathon.

---

## 1. Idea Validation

Validate that the game loop, pitch, and judge pillars stay sharp and playable.

- Stress-test the **5-second clarity** rule: can a new player explain the game after one sentence?
- Pressure-check core mechanics with outsiders (unwrap vs steal, steal cap, Freeze / Blind Swap, Solo vs 5 Bots).
- Flag anything that feels confusing, unfair, or slow before it ships into the UI or demo script.
- Keep the pitch aligned with the hackathon theme (**Play the Market: Entertainment Finance**) and the CoinGecko long-tail angle.
- Run quick feedback loops after each playable milestone and feed concrete changes back to the build owner.

### Deliverables
- Short validation notes after each major UI/demo pass
- A one-sentence pitch + 3 bullet “why we win” list kept current
- A judge FAQ: what is PER, why Solo vs Bots matters, how real SPL settlement works

---

## 2. UI / UX

Own the look, flow, and first-impression quality of the product surface.

- Landing page hierarchy: brand first, then one clear primary CTA — **Play Solo vs. 5 Bots**
- Game table readability: sealed vs opened bags, steal badges (`0/2`, `1/2`, `LOCKED`), turn timer, owner cues
- Power-up affordances for Freeze and Blind Swap (usable once, obvious state)
- Live market drama UI: price, % change, sparkline — readable at a glance during a 10-second turn
- Victory / settlement screen: token won, MagicBlock ER settlement status, Solscan link, Play Again
- Mobile + desktop sanity checks so the demo never breaks on a judge’s device
- Partner with engineering on Framer Motion juice without cluttering the first viewport or burying the brand

### Guardrails (from product rules)
- Protect Solo vs 5 Bots as the happy path
- Prefer one composition per viewport; avoid dashboard clutter on the landing experience
- Keep actions obvious under time pressure — no buried critical buttons

### Deliverables
- UI checklist mapped to Phases 4–5 in `agents.md`
- Annotated flow for Landing → Lobby/Session → Match → Victory
- Polish punch-list for Day 6 (animations, feedback states, mute, victory modal)

---

## 3. Project Promotion

Make the project discoverable and memorable for judges, builders, and social.

- Craft social posts (X / Telegram / Discord) around the hook: *steal pumping long-tail bags in 2 minutes on Solana*
- Prepare submission copy for Solana Blitz v11 and CoinGecko Long Tail (problem, solution, MagicBlock stack, demo link)
- Help structure the **90-second demo video** beat sheet from `agents.md`
- Assemble visual assets: logo usage, screenshots, GIFs of unwrap/steal/pump moments
- Coordinate outreach in MagicBlock / Solana builder channels without overselling unfinished features
- Keep a living promo kit: one-liner, repo link, live demo URL, Solscan example tx, architecture blurb

### Deliverables
- Demo script outline (0:00–1:30)
- Submission blurbs (short + long)
- Promo asset folder checklist (screenshot set, GIF, thumbnail, architecture slide)

---

## Working Cadence

| Cadence | Responsibility |
| :--- | :--- |
| Daily | Validate one UX or pitch risk; leave notes for the builder |
| Mid-sprint | UI pass on landing + game table; capture feedback |
| Pre-submit | Lock promo kit, demo script, and submission text |

---

## Success Criteria

Anurag’s lane is successful when:

1. A cold judge understands and starts Solo vs 5 Bots in under 10 seconds.
2. The UI sells drama (steal, pump, lock, settle) without needing a whitepaper.
3. The project has a crisp pitch, polished visuals, and a ready 90-second demo story for submission day.

---

## Reference

Read and stay synced with the master build guide: [`agents.md`](./agents.md)

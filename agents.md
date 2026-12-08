# Agents.md — White Elephant Markets

> **Master Specification, Architecture & Phased Build Guide**  
> **Event:** Solana Blitz v11 (Dec 15 – Dec 22) | **Theme:** Play the Market: Entertainment Finance  
> **Bonus Track:** CoinGecko Long Tail Hackathon (Long-tail Solana SPL tokens)

---

## 1. Project Overview

**White Elephant Markets** is a fast-paced, 2-minute real-time social party game on Solana where 6 players stake into a shared pot that populates 6 mystery bags filled with real, volatile long-tail SPL tokens of uneven value. Players take rapid 10-second turns with zero fees and zero wallet popups—either unwrapping a hidden bag or stealing an already-opened bag whose token is pumping live on screen. When the match ends, the Ephemeral Rollup commits back to Solana and every player receives the **actual SPL tokens** inside the bag in front of them directly in their wallet.

### Non-Negotiable Judge-Winning Pillars
1. **5-Second Clarity:** Anyone can understand the game instantly without reading a whitepaper.
2. **Load-Bearing MagicBlock Stack:**
   - **Private Ephemeral Rollups (PER):** Unopened bag contents remain hidden onchain so players cannot peek via block explorers.
   - **MagicBlock VRF:** Provably fair assignment of bag rarity tiers and token compositions.
   - **Zero-Fee ER + Session Keys:** Instant 10-second turns, steals, and power-ups with zero wallet popup friction.
3. **Zero Empty-Lobby Friction:** Must include an instant **"Solo vs. 5 Bots"** mode right on the landing screen so judges can play a full-speed 6-player match alone within 10 seconds.
4. **Real Ownership:** Real SPL token transfers on Solana Devnet at match end, complete with a clickable **Solscan settlement link** on the victory screen.

---

## 2. Core Game Rules & Mechanics

### Setup & Bag Distribution
- **Players:** 6 seats per room (Multiplayer OR 1 Human + 5 AI Bots).
- **Buy-In:** 10 Devnet USDC (or test SPL entry token) per player = 60 USDC total pool.
- **6 Mystery Bags (Uneven Value Tiers):**
  - `1x Whale Bag` (~$25 value in a trending long-tail token)
  - `4x Mid Bags` (~$8–$10 value each in volatile long-tail tokens)
  - `1x Meme Dust Bag` (~$3 value in a micro-cap meme token)
- **Privacy:** All 6 bags start **sealed** inside MagicBlock PER. Neither the frontend nor an onchain explorer can read which bag holds which token until unwrapped.

### Turn Loop & Steal Mechanics
- **Turn Order:** Randomized via VRF at game start.
- **Turn Timer:** 10 seconds per human turn (2 seconds per bot turn in Solo mode). Auto-unwraps a random sealed bag if timer expires.
- **Actions on Your Turn:**
  1. **Unwrap:** Open any sealed bag. Its token, quantity, and live USD value are revealed to all players.
  2. **Steal:** Take any already-opened, unlocked bag from another player. The stolen-from player immediately gets a bonus turn to unwrap a sealed bag or steal a *different* open bag.
- **Anti-Loop Rules:**
  - **Steal Cap:** A bag **locks permanently** after being stolen **2 times**.
  - **No Immediate Steal-Back:** You cannot immediately steal back the exact bag that was just stolen from you on the same chain.

### Power-Ups (1 Free Use Per Player Per Match)
- **Freeze:** Locks your current bag for 1 full turn cycle so nobody can steal it while its token is pumping.
- **Blind Swap:** Force-swap your current bag with any other unlocked open bag.

### Live Market Drama
- Every opened bag displays its **real-time token price**, **live % change since match start**, and a **mini sparkline**.
- If a bag's token pumps mid-round, its USD value updates live, creating urgent steal targets.

### Match End & Settlement
- Match ends when all 6 bags are unwrapped and the final turn/steal chain resolves (or the 2-minute global clock expires).
- The Ephemeral Rollup commits final ownership state to Solana Devnet.
- The Anchor program releases the actual SPL tokens from the match escrow vault to each player's wallet.

---

## 3. Technical Stack & Architecture

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Smart Contracts** | Rust, Anchor Framework (`>=0.30`) | Game state machine, escrow vaults, SPL settlement |
| **Rollup & Privacy** | MagicBlock `ephemeral-rollups-sdk` | Delegation, zero-fee ER execution, PER (Intel TDX TEE) |
| **Randomness** | MagicBlock VRF | Fair turn order & mystery bag tier/token assignment |
| **UX / Signing** | MagicBlock Session Keys | Sign once at lobby entry; zero popups during gameplay |
| **Frontend** | Next.js (App Router), TypeScript, Tailwind CSS | Responsive, snappy consumer web app |
| **Animations & Audio** | Framer Motion, Canvas Confetti, Web Audio API | Bag unwrap reveals, steal fly-animations, countdown ticks |
| **Price Feeds** | CoinGecko API (long-tail tokens) + Devnet Volatility Fallback | Live USD valuation & sparklines on opened bags |
| **Wallet** | `@solana/wallet-adapter-react` | Phantom, Solflare, Backpack support |

---

## 4. Onchain Program Design (Anchor)

### Core Accounts
- **`GameSession` (PDA: `["game", game_id]`)**
  - `game_id: u64`
  - `authority: Pubkey`
  - `status: GameStatus` (`Waiting`, `Active`, `Settled`)
  - `players: [Pubkey; 6]`
  - `is_bot: [bool; 6]`
  - `turn_order: [u8; 6]`
  - `current_turn_index: u8`
  - `last_stolen_bag: Option<u8>`
  - `turn_deadline: i64`
  - `bags: [BagPublicState; 6]` (only shows `is_opened`, `owner`, `steal_count`, `is_frozen`, and `revealed_mint` / `revealed_amount` *after* unwrap)
- **`SecretBagVault` (PER-Protected Account, PDA: `["secret", game_id]`)**
  - Stores the hidden `[BagSecret; 6]` (`token_mint`, `amount`, `tier`) generated by VRF.
  - Read-restricted via MagicBlock PER permissions until `unwrap_bag` copies the specific bag's data into `GameSession.bags[i]`.
- **`PlayerSession` (Session Key mapping)**
  - Authorizes an ephemeral browser keypair to sign `unwrap_bag`, `steal_bag`, and `use_powerup` on the ER without wallet prompts.

### Core Instructions
1. `initialize_game(game_id, mode: Multiplayer | SoloVsBots)` — Creates `GameSession`, funds escrow with devnet SPL tokens.
2. `join_game()` — Joins an open seat (or auto-fills remaining 5 seats with bots in Solo mode).
3. `delegate_game()` — Delegates `GameSession` and `SecretBagVault` to MagicBlock ER/PER.
4. `request_vrf_setup()` & `consume_vrf_setup()` — Assigns hidden bag contents and random turn order.
5. `unwrap_bag(bag_index)` — Reveals bag from `SecretBagVault` to `GameSession`, assigns owner, advances turn.
6. `steal_bag(bag_index)` — Validates steal cap (`< 2`), not frozen, not immediate steal-back; transfers bag ownership, increments `steal_count`, triggers stolen-from player's bonus turn.
7. `use_powerup(powerup_type, target_bag)` — Applies `Freeze` or `BlindSwap` (once per player).
8. `execute_bot_turn()` — Deterministic/smart bot action (steals high-value pumping bag or unwraps sealed bag).
9. `commit_and_settle()` — Undelegates/commits ER state back to Solana Devnet and transfers actual SPL tokens from escrow to each player's ATA.

---

## 5. Phased Implementation Roadmap (7-Day Sprint)

### Phase 0: Environment, Scaffolding & Resources (Day 1 — Morning)
- [ ] Initialize monorepo structure:
  - `/programs/white-elephant` (Anchor Rust program)
  - `/app` (Next.js 14+ TypeScript + Tailwind frontend)
  - `/scripts` (Devnet SPL token minting & vault seeding scripts)
- [ ] Install Solana CLI, Anchor CLI, Node.js, and MagicBlock CLI/SDK.
- [ ] Join MagicBlock Telegram Builders group and pull the latest **PER + VRF + ER starter template** from `docs.magicblock.gg`.
- [ ] Create 6 Devnet SPL test tokens representing long-tail Solana assets (e.g., `WIF-DEV`, `BONK-DEV`, `POPCAT-DEV`, `JUP-DEV`, `PYTH-DEV`, `DUST-DEV`) and mint supply to a devnet faucet/escrow wallet.
- **Exit Criteria:** `anchor build` succeeds and Next.js dev server connects to Solana Devnet.

### Phase 1: Core Anchor Game State Machine (Day 1 — Day 2)
- [ ] Implement `GameSession`, `BagPublicState`, and `GameStatus` structs.
- [ ] Write core instructions: `initialize_game`, `join_game`, `unwrap_bag`, `steal_bag`, `use_powerup`, `execute_bot_turn`.
- [ ] Enforce all anti-loop rules (steal cap = 2, lock state, no immediate steal-back, 1 power-up per player).
- [ ] Write Anchor TypeScript unit tests simulating a full 6-player match from start to finish on localnet.
- **Exit Criteria:** All Anchor tests pass, covering unwrap, steal, steal-cap lock, freeze, and turn progression.

### Phase 2: MagicBlock Stack Integration — ER, PER, VRF & Session Keys (Day 2 — Day 3)
- [ ] Add `#[ephemeral]` and delegation/undelegation macros from `ephemeral-rollups-sdk`.
- [ ] Implement `delegate_game` to move active match accounts onto the MagicBlock Ephemeral Rollup.
- [ ] Integrate **MagicBlock PER** for `SecretBagVault` so unopened bag contents cannot be read by players before `unwrap_bag`.
- [ ] Integrate **MagicBlock VRF** to randomize bag tiers and turn order on match start.
- [ ] Integrate **Session Keys** so the player approves once at lobby entry and all in-game turns sign automatically.
- **Exit Criteria:** End-to-end test on Devnet + MagicBlock ER proves zero-fee, sub-second turns with hidden bag state.

### Phase 3: Devnet SPL Vaults & Real Onchain Settlement (Day 4)
- [ ] Build the escrow vault initialization and token seeding logic (6 bags populated with real Devnet SPL tokens).
- [ ] Implement `commit_and_settle` to commit final ER state back to Solana Devnet and execute SPL `transfer` instructions to each human player's Associated Token Account (ATA).
- [ ] Add a one-click **"Faucet / Get Test USDC"** button in the UI so judges never get blocked by missing devnet funds.
- **Exit Criteria:** Completing a match on Devnet visibly deposits real SPL tokens into the player's Phantom/Solflare wallet with a verifiable Solscan transaction hash.

### Phase 4: Frontend Core, Live Price Engine & Solo-vs-Bots Mode (Day 4 — Day 5)
- [ ] Build the Landing Page with two clear CTAs:
  - **Play Solo vs. 5 Bots (Instant Demo)** — primary highlighted button.
  - **Create / Join Multiplayer Room** — shareable room code.
- [ ] Build the Game Table UI:
  - 6-bag grid with sealed vs. revealed states, steal-count badges (`0/2`, `1/2`, `LOCKED`), and owner avatars.
  - Live 10-second turn countdown bar + active player highlight.
  - Action bar for `Freeze` and `Blind Swap` power-ups.
- [ ] Integrate **CoinGecko API** for live long-tail token prices, with a smooth WebSocket/polling micro-volatility layer so prices tick visibly every 2 seconds during the 2-minute match.
- [ ] Wire up the Bot Turn loop in Solo mode (bots wait 1.5–2 seconds, then call `execute_bot_turn` on the ER).
- **Exit Criteria:** A judge can open the URL, connect wallet, click "Play Solo vs. 5 Bots", play a complete 2-minute match with zero popups, and receive real SPL tokens.

### Phase 5: Game Juice, Animations, Sound & Polish (Day 6)
- [ ] Add Framer Motion animations:
  - Mystery bag shake & burst reveal on unwrap.
  - Smooth "steal" flight animation when a bag moves from one player to another.
  - Ice/frost overlay on `Freeze` power-up and padlock snap on 2nd steal.
  - Green pulse / red flash on live price ticks (`+$1.42 (+8.4%)`).
- [ ] Add lightweight Web Audio API sound effects (unwrap pop, steal siren, lock clank, countdown tick, victory fanfare) with a mute toggle.
- [ ] Build the **Victory & Settlement Modal**:
  - Shows the exact token & quantity won.
  - Displays "Settled on Solana via MagicBlock ER" status.
  - Includes a clickable **"View on Solscan"** button and a **"Play Again"** button.
- **Exit Criteria:** The app feels like a polished Web2 party game while visibly proving Web3 ownership.

### Phase 6: Testing, Demo Video, Deployment & Submission (Day 7)
- [ ] Deploy frontend to Vercel and verify environment variables (Devnet RPC, MagicBlock ER RPC, CoinGecko API key).
- [ ] Run 5 full end-to-end playthroughs (both Solo vs. Bots and 2-browser Multiplayer) on production URL.
- [ ] Record a tight **90-second demo video**:
  - 0:00–0:15: The hook & rules in 1 sentence.
  - 0:15–0:55: Live gameplay (zero-popup unwrap, live price pump, stealing a Whale Bag, using Freeze).
  - 0:55–1:15: ER commit -> Phantom wallet opens showing real SPL tokens received + Solscan proof.
  - 1:15–1:30: Architecture slide highlighting MagicBlock ER + PER + VRF + CoinGecko long-tail tokens.
- [ ] Submit to **Solana Blitz v11** (`https://build.magicblock.app/?stage=blitz#submit`) and **CoinGecko Long Tail Hackathon** (if eligible).

---

## 6. Agent Rules & Coding Guidelines

When an AI coding agent works on this repository, it **MUST** follow these rules:
1. **Never Fake Settlement:** Do not simulate token payouts in React state. Always execute real Devnet SPL transfers via `commit_and_settle`.
2. **Protect the Happy Path:** Never break "Solo vs. 5 Bots" mode. Every PR/edit must keep the single-player instant demo fully playable.
3. **Zero Wallet Popups In-Game:** All mid-game actions (`unwrap_bag`, `steal_bag`, `use_powerup`) must sign through the Session Key against the MagicBlock ER endpoint—never prompt Phantom/Solflare mid-turn.
4. **Resilient Price Feeds:** If CoinGecko API rate-limits during judging, automatically fall back to a cached base price + deterministic live volatility ticker so the UI never shows `$0.00` or `NaN`.
5. **Keep State Minimal:** Keep Anchor account sizes small and fixed-length (`[T; 6]`) to avoid reallocation issues during ER delegation.

---

## 7. Key Resources & Links

- **MagicBlock Documentation (ER, PER, VRF, Automation):** `https://docs.magicblock.gg`
- **Solana Blitz v11 Submission Portal:** `https://build.magicblock.app/?stage=blitz#submit`
- **Anchor Framework Docs:** `https://www.anchor-lang.com/docs`
- **Solana Wallet Adapter:** `https://github.com/anza-xyz/wallet-adapter`
- **CoinGecko API Docs:** `https://docs.coingecko.com`
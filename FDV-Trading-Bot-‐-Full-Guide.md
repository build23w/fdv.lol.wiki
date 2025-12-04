
<img width="1024" height="1024" alt="image" src="https://github.com/user-attachments/assets/7c3dc534-bc77-4fdf-87c9-2bdcb902f47e" />


# **FDV Trading Bot - Full Guide**

The bot scans for strong movers (“leaders”), takes entries when conditions look clean, manages risk automatically, and exits using take-profit, stop-loss, trailing, and momentum/health evaluations.  
You decide how selective it is, how large it buys, and how fast it reacts.

---

### FDV community strategy 2025-12-04

# FDV Community Suggested Strategy (FDV.lol)

## Core Settings
- **Lifetime (mins):** 9275  
- **Buy % of SOL:** 20.00  
- **Min Buy (SOL):** 0.06  
- **Max Buy (SOL):** 1.06  
- **Min Edge (%):** -3  
- **Warming decay (%/min):** 0.25  
- **TP (%):** 12  
- **SL (%):** 8  
- **Trail (%):** 6  
- **Slippage (bps):** 250  

## Toggles
- **Multi-buy:** No  
- **Leader:** No  
- **Dust:** No  
- **Warming:** Yes  
- **Stealth:** No  

---

# Advanced Settings
- **Warming min profit (%):** 21  
- **Warming floor (%):** -1.5  
- **Decay delay (s):** 15  
- **Auto release (s):** 120  
- **Max loss (%):** 8  
- **Max loss window (s):** 30  
- **Primed consec:** 1  
- **Edge min excl (%):** -3  
- **Rebound min score:** 0.34  
- **Rebound lookback (s):** 45  
- **Friction snap (SOL):** 0.002  

## Final Gate
- **Final gate:** On  
- **Final gate min start:** 2  
- **Final gate Δscore:** 1.8  
- **Final gate window (ms):** 20000  

---

Our balanced community strategy focuses on:
- Moderate entries (20% balance buys)
- Tight but forgiving edge (-3%)
- Healthy warming logic (21% target, gradual decay, 120s auto release)
- Mid-range TP/SL/Trail (12/8/6)
- Strong final-gate filtering (Δscore 1.8 over 20s)
- No multi-buy, no leader mode — clean single-position trading
- Conservative dust/stealth behavior (both off)

This setup is built to:
- Catch early movers with warming
- Manage risk tightly on drops
- Avoid over-trading
- Hold through decent momentum without overstaying

[JOIN us on Telegram t.me/fdvlolgroup](https://t.me/fdvlolgroup)

---

# **Quick Start (5 Steps)**

## **1. Set up your RPC**
- Paste a CORS-enabled Solana RPC URL into **RPC (CORS)**.  
- If your RPC provider requires headers, paste them as JSON into **RPC Headers (JSON)**.

## **2. Create and fund your Auto Wallet**
- Click **Generate** to create a new trading wallet.  
- Copy the **Address** and send SOL to it.  
- **Deposit Balance** will update once the funds land.

## **3. Choose your profit destination**
- **Recipient (SOL)** = your main wallet (this is where the bot sends funds when you hit **Return**).

## **4. Set your session length (optional)**
- **Lifetime (mins)**:
  - `0` = run until you manually hit **Stop**
  - Or set a duration like `60` for timed sessions

## **5. Pick your base settings and press Start**
Set:
- Buy %, Min/Max Buy
- TP / SL / Trail
- Slippage (bps)

Then click **Start**.  
Watch the top bar for PnL, open positions, time left, and your last trade.

---

# **What Each Control Does**

## **Top Buttons**
- **Generate** — Creates a fresh auto wallet for trading.  
- **Address** — Copies the auto wallet address.  
- **Return** — Sells everything and sends SOL to your Recipient wallet (leaves a tiny rent buffer).  
- **Wallet** — Shows your holdings: sellable tokens vs dust. Includes **Dump Wallet** to exit everything immediately.  
- **Help / Log** — Opens the guide and lets you copy the full log.  
- **Export Wallet.json** — Saves your wallet and any previous stealth wallets for backup/recovery.

---

# **Core Inputs**

### **RPC (CORS), RPC Headers**
How the bot connects to Solana.

### **Auto Wallet, Deposit Balance**
Your trading wallet and current SOL balance.

### **Recipient (SOL)**
Where profits go when you press **Return**.

### **Lifetime (mins)**
Optional auto-stop timer.

---

# **Sizing & Risk**

- **Buy % of SOL** — Percentage of available SOL used per buy.  
- **Min Buy / Max Buy (SOL)** — Boundaries for position size.  
- **Min Edge (%)** — Only enter if the round-trip expectation meets this threshold (ATA rent excluded).  
- **Warming decay (%/min)** — When Warming is enabled, the profit goal relaxes slowly over time.  
- **TP (%)** — Take-profit level; partial TPs scale proportionally if enabled.  
- **SL (%)** — Hard stop-loss level.  
- **Trail (%)** — Trailing stop once profits hit “min profit to trail.”  
- **Slippage (bps)** — Router slippage buffer.  
  - 100 bps = 1%  
  - Buys usually perform best with 200–300 bps; sells adjust automatically.

---

# **Toggles**

- **Multi-buy** — Allows more than one buy per scan tick.  
- **Leader (Hold)** — Always hold the top leader; rotate when leadership changes.  
- **Dust** — Allows cleanup/selling of tiny leftover amounts.  
- **Warming** — Enables smarter early entries + higher profit targets that “warm” and decay intelligently.  
- **Stealth** — After closing positions, the bot moves the SOL into a fresh wallet and archives the old one for privacy.

---

# **Hold-Time Slider**

- **Hold** — A soft hold window (e.g., 70–90s) used together with the observer and warming logic.  
- **∞ (Dynamic)** — Let the observer adjust hold time according to entry strength.

---

# **Advanced Controls (Optional but Very Strong)**

### **Warming Controls**
- **Warming min profit (%)** — The initial target the warming hold aims for.  
- **Warming floor (%)** — The lowest the decaying target can fall to.  
- **Decay delay (s)** — Wait time before warming begins to decay.  
- **Auto release (s)** — Maximum warming duration before exiting.

### **Risk & Confirmation**
- **Max loss (%) / window (s)** — Cuts warming positions early if they dump too fast.  
- **Primed consec** — Number of consecutive upticks required before early entries.  
- **Edge min excl (%)** — Stricter Min Edge just for warming-driven entries.

### **Rebound Logic**
- **Rebound min score + lookback** — Delays a sell briefly if a bounce signal appears.

### **Order Efficiency**
- **Friction snap (SOL)** — Slightly increases undersized orders to avoid fees consuming the entire order.

### **Final Gate**
A last buy filter:
- **Final gate:** On/Off  
- **Min start** — Minimum pump score required  
- **Δscore** — Required acceleration  
- **Window (ms)** — How fast that acceleration must occur

---

# **How the Bot Thinks (Plain English)**

### **1. Picks candidates**
It watches leaders, filters out weak or blacklisted ones, and performs a health check via the observer.

### **2. Final Pump Gate**
It only buys if the pump score jumps sharply inside a short time window.

### **3. Edge Gate**
It estimates the buy → sell cycle (minus ATA rent) and requires it to meet your Min Edge + a small safety buffer.

### **4. Minimum Viable Size**
It avoids orders so tiny that fees would erase them, unless friction snap boosts them.

### **5. Position Management**
- Take-profit  
- Stop-loss  
- Trailing stop  
- Fast Exit on sharp drops or momentum reversals  
- Dynamic hard stops based on liquidity and slopes  
- Rebound-delay logic to avoid selling into micro-bounces  
- Warming hold for higher profit targets with intelligent decay  
- Max hold used as a final fallback

### **6. Dust & Cooldowns**
Partial sells can leave leftovers; the bot classifies “below-notional” amounts as dust and avoids hitting bad routes repeatedly.

---

# **Good Default Settings (Safe Starters)**

- **Buy %:** 0.15–0.25  
- **Min/Max Buy:** 0.06–0.30 SOL  
- **Min Edge:** ~–4%  
  - Warming edge excl: –1.5% to –2.5%  
- **TP / SL / Trail:** 10–15% / 4–6% / 6–10%  
- **Slippage:** 200–300 bps  
- **Warming:** On (decay ~0.25%/min, auto-release 60–90s)  
- **Final Gate:** On (Min start ~2, Δscore ~3, Window 10–15s)  
- **Hold:** 60–90s, Dynamic ON

---

# **Strategy Examples**

## **A) Conservative Warming Rider (Cleaner Trends)**
- Buy % ~0.15  
- Min/Max Buy: 0.06 / 0.30–0.50 SOL  
- Min Edge: –3%, buffer ~0.2–0.3  
- Warming: On  
  - Min profit ~100%  
  - Decay 0.25  
  - Floor –2  
  - Auto release ~90s  
  - Max loss 6% / 30s  
- Final Gate: On (Min start 2, Δscore 3, Window 10–15s)  
- TP/SL/Trail: 12 / 5 / 8  
- Hold: 70–90s, Dynamic ON

---

## **B) Fast Scalper (Hit Spikes, Exit Quick)**
- Buy %: 0.25–0.30  
- Keep Max Buy small: 0.1–0.2 SOL  
- Min Edge: –5%  
- Warming: optional; if on, use lower min profit (40–60%)  
- Fast Exit: tighter stops (2–3% hard stop, trail arm 4–5%, trail 8–10%)  
- TP/SL/Trail: 10–15 / 3–5 / 6–8  
- Hold: 45–60s

---

## **C) Leader Rotation (Follow the Top Gainer)**
- Leader (Hold): Yes  
- Multi-buy: No  
- Min Edge: –2 to –3% (buffer ~0.15)  
- Warming Edge Excl: –0.5 to –1%  
- Warming: On  
  - Min profit 100–150%  
  - Decay ~0.2  
  - Auto release ~120s  
- Final Gate: moderate (Min start 1.5–2, Δscore 2–3, Window 12–18s)  
- Use Fast Exit + Dynamic hard stop for safety during rotations

---

## **D) Dust Grinder (Wallet Cleanup Mode)**
- Dust: ON  
- dustMinSolOut: 0.004–0.006  
- Min Edge: allow lower (–6%) for sells  
- Mainly used to clean out tiny leftover balances over time

---

# **Reading the Status Display & Log**

### **Status Header Shows**
- PnL (SOL/USD)  
- Current state  
- Wallet balance  
- Open positions  
- Remaining time  
- Last trade info

### **Log Shows**
- Entries and exits  
- Edge and gate decisions  
- Warming, rebound, cooldown logic  
- Blacklist triggers  
- RPC backoffs and provider errors

---

# **Tips & Gotchas**

- **RPC Backoff:** Seeing 429/403 means the bot slows down automatically to avoid hitting rate limits.  
- **Owner Scan Disabled:** Some RPC providers block certain lookups; bot switches to safe fallback mode.  
- **Small Balance Behavior:** The bot won’t place orders so tiny that fees would consume them.  
- **Stop vs Return:**  
  - **Stop** = pause actions  
  - **Return** = exit everything and send SOL to your Recipient wallet

---

# **Friendly Reminder**
This isn’t financial advice. Start small, test first, and never trade more than you’re comfortable losing.  
You’ve got this.

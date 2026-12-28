# How to Build This Template in Notion

## Step-by-Step (30-45 minutes)

---

## Step 1: Create a New Page
- Title: "DeFi Command Center"
- Icon: 🏦 or ⚡
- Cover: Use a dark gradient or crypto-themed image from Unsplash

---

## Step 2: Create Database — "Wallets"
1. Click + → Database → Table
2. Name it "🔑 Wallets"
3. Add properties:
   - Wallet Name (Title) — already exists
   - Address (Text)
   - Chain (Multi-select) → add: Ethereum, Arbitrum, Base, Polygon, Avalanche, Optimism, BSC, Solana
   - Total Value (Number, format: USD)
   - Purpose (Text)

4. Add 2-3 sample entries:
   - "Main Hot Wallet" | 0xBaB...7b7 | Ethereum, Arbitrum | $2,500 | "Active trading"
   - "Hardware Ledger" | 0x123...abc | Ethereum | $10,000 | "Long-term holds"
   - "DeFi Degen" | 0xdef...789 | Base, Optimism | $500 | "Yield farming"

---

## Step 3: Create Database — "Active Positions"
1. New database → Table
2. Name: "📊 Active Positions"
3. Properties:
   - Position (Title)
   - Protocol (Select) → Aave, Compound, Morpho, Uniswap, Lido, Eigenlayer, Pendle, Curve, Maker, Hyperliquid
   - Chain (Select) → same chains
   - Type (Select) → Lending, Borrowing, LP, Staking, Restaking, Farming, Vault
   - Asset (Text)
   - Amount (Number)
   - Value USD (Number, format: USD)
   - APY % (Number, format: percent)
   - Monthly Income (Formula): `prop("Value USD") * prop("APY %") / 12`
   - Health Factor (Number) — only for borrows
   - Entry Date (Date)
   - Status (Select) → Active 🟢, Monitoring 🟡, Exiting 🔴, Closed ⚫
   - Risk (Select) → Low 🟢, Medium 🟡, High 🔴, Degen 💀
   - Wallet (Relation → Wallets database)

4. Add 5-6 sample entries with realistic data:
   - "USDC Supply Aave" | Aave | Arbitrum | Lending | USDC | 5000 | $5000 | 4.2% | Active | Low
   - "ETH/USDC LP" | Uniswap | Base | LP | ETH/USDC | 2 ETH | $3800 | 12% | Active | Medium
   - "stETH Staking" | Lido | Ethereum | Staking | stETH | 3 | $5700 | 3.5% | Active | Low
   - "WBTC Borrow" | Aave | Ethereum | Borrowing | WBTC | 0.1 | -$6500 | -2.1% | HF=1.45 | Monitoring | Medium
   - "Points Farming" | Eigenlayer | Ethereum | Restaking | ETH | 2 | $3800 | ??? | Active | Medium

---

## Step 4: Create Database — "Transactions"
1. New database → Table
2. Name: "📝 Transaction Log"
3. Properties:
   - Date (Date)
   - Action (Select) → Deposit, Withdraw, Swap, Claim, Bridge, Approve, Borrow, Repay
   - Protocol (Select) → same as above
   - Chain (Select)
   - Token In (Text)
   - Amount In (Number)
   - Token Out (Text)
   - Amount Out (Number)
   - Gas Fee USD (Number, format: USD)
   - TX Link (URL)
   - Notes (Text)

---

## Step 5: Create Database — "Yield Farms"
1. Name: "🌾 Yield Farms"
2. Properties:
   - Farm (Title)
   - Protocol (Select)
   - Chain (Select)
   - Deposited (Number, USD)
   - Current Value (Number, USD)
   - Rewards Earned (Number, USD)
   - IL (Number, USD) — negative means loss
   - Net P/L (Formula): `prop("Current Value") - prop("Deposited") + prop("Rewards Earned") + prop("IL")`
   - APY (Number, %)
   - Status (Select) → Active, Harvesting, Exited

---

## Step 6: Create Database — "Airdrops"
1. Name: "🪂 Airdrop Pipeline"
2. Properties:
   - Project (Title)
   - Chain (Select)
   - Status (Select) → Researching, Farming, Snapshot Done, Claiming, Received, Missed
   - Actions (Multi-select) → Bridge, Swap, LP, Testnet, Social, Stake, Vote
   - Est. Value (Number, USD)
   - Actual Value (Number, USD)
   - Deadline (Date)
   - Priority (Select) → High, Medium, Low
   - Notes (Text)

---

## Step 7: Create Database — "Monthly P&L"
1. Name: "📈 Monthly P&L"
2. Properties:
   - Month (Title) — "August 2026"
   - Starting Value (Number, USD)
   - Ending Value (Number, USD)
   - Net Change (Formula): `prop("Ending Value") - prop("Starting Value")`
   - Yield Income (Number, USD)
   - Trading P/L (Number, USD)
   - Gas Spent (Number, USD)
   - Airdrop Income (Number, USD)
   - Total Profit (Formula): `prop("Yield Income") + prop("Trading P/L") + prop("Airdrop Income") - prop("Gas Spent")`

---

## Step 8: Create Views

### On "Active Positions" database:
1. **Gallery View** — "Dashboard" — show as cards with Value, APY, Status visible
2. **Board View** — "By Chain" — group by Chain property
3. **Board View** — "By Protocol" — group by Protocol
4. **Table View** — "High Risk" — filter: Risk = High OR Health Factor < 1.5
5. **Table View** — "Income Sorted" — sort by Monthly Income descending

### On "Airdrops" database:
1. **Board View** — "Pipeline" — group by Status (Kanban style)

### On "Transactions" database:
1. **Calendar View** — "TX Calendar"

---

## Step 9: Build the Dashboard Page

Create the main page layout:

```
🏦 DeFi Command Center
━━━━━━━━━━━━━━━━━━━━━

[Callout Block] 💰 Total Portfolio: $XX,XXX | Monthly Yield: $XXX

━━ Quick Stats ━━
[Linked Database] Active Positions → Gallery View (limit 5)

━━ By Chain ━━
[Linked Database] Active Positions → Board View (By Chain)

━━ Risk Monitor ━━
[Linked Database] Active Positions → High Risk Filter

━━ Airdrop Pipeline ━━  
[Linked Database] Airdrops → Board View

━━ This Month ━━
[Linked Database] Monthly P&L → latest entry

━━ Recent Transactions ━━
[Linked Database] Transactions → sort by date, limit 10
```

---

## Step 10: Add Bonus Pages

### Page: "📖 Getting Started"
```
Welcome to your DeFi Command Center!

Here's how to use this template:
1. Add your wallets to the Wallets database
2. Log each DeFi position in Active Positions
3. Track every transaction in the Transaction Log
4. Monitor yield farms separately in Yield Farms
5. Keep your airdrop targets in the Pipeline
6. Review your Monthly P&L at the end of each month

Tips:
- Update values weekly (or connect to DeBank/Zapper for live data)
- Set a reminder to check Health Factors daily if you're borrowing
- Close positions in the tracker when you exit (don't delete — keep history)
```

### Page: "⚠️ Risk Framework"
```
Before entering any position, check:

□ Is the protocol audited? (Check: defisafety.com)
□ TVL > $10M? (Check: defillama.com)
□ Team doxxed or anon?
□ How long has it been live? (>6 months preferred)
□ Insurance available? (Nexus Mutual, InsurAce)

Risk Levels:
🟢 Low: Blue chip protocols (Aave, Lido, Maker) on mainnet
🟡 Medium: Established protocols on L2s, or newer protocols with audits
🔴 High: New protocols, unaudited, or high-leverage positions
💀 Degen: Points farming, new chains, memecoin LPs
```

---

## Step 11: Polish & Prepare for Sale
1. Remove all personal data, use SAMPLE data only
2. Make the template visually clean (consistent icons, colors)
3. Test: Duplicate the page → make sure everything works
4. Take 4-5 screenshots for the listing
5. Export as Notion template link

---

## TIME ESTIMATE: 45-60 minutes to build in Notion
## THEN: 15 minutes to list on Gumroad + Etsy

# Product #1: DeFi Portfolio Tracker — Notion Template

## Price: $19
## Platforms: Gumroad, Etsy, Your Platform

---

## PRODUCT NAME OPTIONS:
- "DeFi Command Center — Track Every Position Across Every Chain"
- "The DeFi Portfolio OS — Notion Template"
- "Multi-Chain DeFi Tracker for Notion"

---

## WHAT IT INCLUDES:

### Database 1: Wallet Tracker
| Property | Type | Purpose |
|----------|------|---------|
| Wallet Name | Title | "Main Hot Wallet", "Hardware", etc. |
| Address | Text | 0x... |
| Chain | Multi-select | Ethereum, Arbitrum, Base, Polygon, Avalanche, Optimism, BSC |
| Total Value (USD) | Number | Manual or linked |
| Notes | Text | What this wallet is for |

### Database 2: Active Positions
| Property | Type | Purpose |
|----------|------|---------|
| Position Name | Title | "USDC Supply on Aave Arb" |
| Protocol | Select | Aave, Compound, Morpho, Uniswap, Lido, Eigenlayer, etc. |
| Chain | Select | Which chain |
| Type | Select | Lending, Borrowing, LP, Staking, Farming, Restaking |
| Asset | Text | USDC, ETH, etc. |
| Amount | Number | How much deposited/staked |
| Current Value (USD) | Number | Current dollar value |
| APY/APR (%) | Number | Current yield |
| Monthly Income (USD) | Formula | `Amount * APY / 12` |
| Health Factor | Number | For borrows — critical metric |
| Entry Date | Date | When you entered |
| Status | Select | Active, Monitoring, Exiting, Closed |
| Risk Level | Select | Low, Medium, High, Degen |
| Wallet | Relation | Links to Wallet Tracker |
| Notes | Text | Strategy notes |

### Database 3: Transaction Log
| Property | Type | Purpose |
|----------|------|---------|
| Date | Date | When |
| Action | Select | Deposit, Withdraw, Swap, Claim, Bridge, Approve |
| Protocol | Select | Where |
| Chain | Select | Which chain |
| Token In | Text | What you sent |
| Amount In | Number | How much sent |
| Token Out | Text | What you received |
| Amount Out | Number | How much received |
| Gas Fee (USD) | Number | Cost of TX |
| TX Hash | URL | Link to explorer |
| Notes | Text | Why this trade |

### Database 4: Yield Farming Tracker
| Property | Type | Purpose |
|----------|------|---------|
| Farm Name | Title | "ETH/USDC LP on Uniswap Arb" |
| Protocol | Select | Which DEX/protocol |
| Chain | Select | Chain |
| Deposited Value | Number | What you put in |
| Current Value | Number | What it's worth now |
| Rewards Earned | Number | Accumulated rewards |
| IL (Impermanent Loss) | Number | Negative = lost to IL |
| Net Profit/Loss | Formula | `CurrentValue - DepositedValue + Rewards + IL` |
| APY | Number | Current APY |
| Status | Select | Active, Harvesting, Exited |

### Database 5: Airdrop Tracker
| Property | Type | Purpose |
|----------|------|---------|
| Project | Title | Name of project |
| Chain | Select | Chain |
| Status | Select | Farming, Snapshot Done, Claimed, Missed |
| Actions Taken | Multi-select | Bridge, Swap, Provide LP, Testnet, Social |
| Estimated Value | Number | Expected airdrop value |
| Actual Value | Number | What you actually got |
| Deadline | Date | Snapshot/claim deadline |
| Notes | Text | What to do |

### Database 6: Monthly P&L Dashboard
| Property | Type | Purpose |
|----------|------|---------|
| Month | Title | "August 2026" |
| Starting Portfolio | Number | Value at month start |
| Ending Portfolio | Number | Value at month end |
| Net Change | Formula | End - Start |
| Yield Income | Number | From lending/staking |
| Trading P&L | Number | From swaps/trades |
| Gas Spent | Number | Total gas fees |
| Airdrop Income | Number | From airdrops |
| Net Profit | Formula | Yield + Trading + Airdrop - Gas |

---

## VIEWS TO INCLUDE:

1. **Dashboard View** — Gallery view showing total portfolio value, top positions, monthly income
2. **By Chain** — Board view grouped by chain (see all positions per chain)
3. **By Protocol** — Board view grouped by protocol
4. **High Risk Positions** — Filtered view showing only positions with HF < 1.5 or Risk = High
5. **Monthly Calendar** — Calendar view of transactions
6. **Income Summary** — Table sorted by monthly income (highest yielding first)
7. **Airdrop Pipeline** — Board view (Farming → Snapshot → Claiming → Done)

---

## BONUS PAGES:

### "Getting Started" Page
- How to use this template
- How to track your positions
- Best practices for DeFi portfolio management

### "Risk Assessment Framework" Page
- How to evaluate protocol risk
- Checklist: audit status, TVL, team, insurance
- When to exit a position

### "Gas Optimization Tips" Page
- Best times to transact (low gas)
- Batch transactions
- L2 bridging strategies

---

## SALES COPY (for Gumroad/Etsy listing):

### Title:
DeFi Portfolio Tracker — Notion Template | Multi-Chain Position Manager

### Description:
Stop tracking your DeFi positions in spreadsheets and browser tabs.

This Notion template gives you a complete command center for your entire DeFi portfolio — across every chain, every protocol, every position.

**What you get:**
- 6 connected databases (Wallets, Positions, Transactions, Yield, Airdrops, P&L)
- 7 pre-built views (Dashboard, By Chain, By Protocol, Risk Monitor, Calendar, Income, Airdrops)
- Automatic monthly income calculations
- Health Factor monitoring for borrow positions
- Airdrop farming pipeline tracker
- Gas fee tracking and optimization tips
- Works for: Aave, Compound, Uniswap, Lido, Eigenlayer, Morpho, and any protocol

**Perfect for:**
- DeFi users managing positions across 3+ chains
- Yield farmers tracking multiple strategies
- Anyone who wants to know their REAL P&L (not just "number go up")

**One-time purchase. Duplicate and customize forever.**

### Tags/Keywords:
DeFi tracker, crypto portfolio, Notion template, yield farming, airdrop tracker, multi-chain, Ethereum, Arbitrum, Base, portfolio management, crypto dashboard

---

## MOCKUP IMAGES NEEDED:
1. Hero image: Dashboard view with sample data (colorful, organized)
2. Position tracker view with multiple chains
3. Monthly P&L showing profit
4. Airdrop pipeline board view
5. Mobile-friendly view

---

## PRICING STRATEGY:
- Launch at $14.99 (introductory)
- Raise to $19.99 after 20 sales
- Bundle with other crypto templates later at $39.99

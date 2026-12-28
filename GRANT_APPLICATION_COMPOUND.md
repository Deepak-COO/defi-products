# Grant Application: Multi-Chain Liquidation Infrastructure for Compound V3

## Applicant
Independent DeFi infrastructure operator running 24/7 liquidation bots across Compound V3 deployments.

## Summary
I operate a fleet of liquidation bots monitoring 331,000+ Compound V3 borrower positions across 10 chains (Ethereum, Arbitrum, Base, Optimism, Polygon, Scroll, Ronin, Unichain, Linea, Mantle). I am requesting a grant to maintain and expand this infrastructure, which directly benefits protocol health by ensuring timely liquidation of underwater positions.

## Problem Statement
Compound V3 relies on external liquidators to call `absorb()` on underwater positions. Without active liquidators:
- Bad debt accumulates in the protocol
- Suppliers bear risk of losses
- Protocol reserves grow negative
- Confidence in the protocol decreases

On niche chains (Ronin, Unichain, Scroll, Mantle), liquidator coverage is extremely thin. I am often the ONLY active liquidator, as evidenced by my successful liquidations on Ronin Compound V3.

## What I've Built

### Infrastructure:
- 16 monitoring bots running 24/7 on VPS
- Coverage of ALL 28 Compound V3 Comet contracts across 10 chains
- Batch health checking via Multicall3 (300 positions per call)
- Automatic execution when positions become liquidatable
- Telegram alerting for all market events
- PM2 process management with auto-restart

### Track Record:
- 202 transactions executed on Ronin Compound V3
- Successfully absorbed multiple underwater positions
- Monitoring 331,000+ unique borrower addresses
- Operational since April 2026

### Chain Coverage:
| Chain | Markets | Borrowers Monitored | Status |
|-------|---------|---------------------|--------|
| Ethereum | 6 | 19,057 | Active |
| Arbitrum | 4 | 51,988 | Active |
| Base | 5 | 185,095 | Active |
| Optimism | 3 | 52,609 | Active |
| Polygon | 2 | ~5,000 | Active |
| Scroll | 1 | 14,022 | Active |
| Ronin | 2 | 480 | Active (executed) |
| Unichain | 2 | 5,996 | Active |
| Linea | 2 | 1,324 | Active |
| Mantle | 1 | 362 | Active |

## Grant Request: $15,000 (payable in COMP)

### Allocation:
| Item | Cost | Purpose |
|------|------|---------|
| VPS hosting (12 months) | $1,200 | 8GB RAM dedicated server |
| RPC endpoints (premium) | $2,400 | Alchemy/QuickNode for reliable block data |
| Gas funding (10 chains) | $3,000 | ETH/native tokens for execution across all chains |
| Development time (ongoing) | $5,400 | Adding new markets, fixing bugs, optimizing |
| Reserve for new chain deployments | $3,000 | When Compound deploys new markets |

### What Compound Gets:
1. **Guaranteed liquidator coverage** on ALL chains including niche ones (Ronin, Unichain, Scroll, Mantle) where no other liquidators operate
2. **Reduced bad debt** — positions absorbed within minutes of becoming liquidatable
3. **Protocol health monitoring** — I can report if certain markets are accumulating concerning positions
4. **Rapid deployment** — when Compound launches on a new chain, I deploy within 48 hours

## Deliverables (quarterly)
1. Report on liquidations executed (tx hashes, amounts, chains)
2. Report on near-liquidation positions being monitored
3. Uptime metrics (target: 99.5%)
4. New chain deployment confirmations

## About Me
- Full-stack blockchain developer
- Experienced with ethers.js, Solidity, multi-chain infrastructure
- Deep understanding of Compound V3 Comet architecture (absorb, buyCollateral, isLiquidatable)
- Operating on Compound since April 2026

## How to Submit
- Compound Grants: https://www.comp.xyz/ (Compound governance forum)
- Create a proposal post in the "Grants" category
- Community votes → if approved, paid in COMP monthly

---

## ALSO APPLY TO:

### Morpho Grants
- You monitor Morpho positions on Robinhood Chain ($260M TVL)
- Same pitch: "I keep your protocol healthy by liquidating"
- Morpho grants: https://morpho.org/grants (check their process)

### Aave Grants DAO
- You run 5 Aave bots across ARB, AVAX, Polygon, OP, Base
- Aave Grants: https://aavegrants.org
- Same pitch adapted for Aave

### Optimism RetroPGF
- Your bots protect Optimism DeFi users
- Retroactive public goods funding
- https://app.optimism.io/retropgf

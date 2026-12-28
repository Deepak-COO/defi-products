# Blockchain Infrastructure Engineer — Portfolio

## Summary
DeFi infrastructure engineer specializing in liquidation systems, MEV, and multi-chain automation. Built and deployed production-grade monitoring and execution systems covering 20+ lending protocols across 15+ EVM chains, processing 600K+ borrower positions in real-time.

---

## Technical Skills

**Blockchain/DeFi:**
- Smart contract interaction (Solidity, ethers.js v6)
- Liquidation mechanics: Aave V2/V3, Compound V2/V3, Euler V2, Morpho Blue, Venus, Silo, Dolomite, LayerBank, Moonwell, Seamless, Kinza, Lendle, BenQi
- Flash loan integration (Aave, Balancer)
- DEX routing (Uniswap V2/V3, Curve, Aerodrome, SushiSwap)
- Oracle systems (Chainlink, Pyth, custom price feeds)
- MEV awareness (Flashbots, private mempools, bundle construction)

**Infrastructure:**
- Multi-VPS deployment (PM2, nohup process management)
- Real-time event monitoring (WebSocket, polling, getLogs)
- Multicall3 batch RPC optimization
- Rate-limit handling, retry logic, RPC failover
- 15+ chain RPC management (public + paid endpoints)

**Languages & Tools:**
- JavaScript/Node.js (ES modules, async/await)
- Solidity (liquidation contracts, flash loan receivers)
- Python (data analysis, CSV export)
- Linux server administration
- Git, SSH, remote deployment

---

## Projects Built

### 1. Multi-Protocol Liquidation Scanner (Production)
**Scale:** 600K+ borrower positions, 20+ protocols, 15 chains

- Scans Borrow events from deployment block to current for each protocol
- Batches health factor checks using Multicall3 (200 calls/batch)
- Buckets positions by risk level (liquidatable, danger, close, near, safe)
- Resumes from saved state on restart
- Runs 24/7 on dedicated VPS with automatic recovery

**Protocols covered:** Aave V2/V3, Compound V2/V3, Euler V2, Venus, Morpho, Dolomite, Silo, LayerBank, Moonwell, Seamless, Kinza, Lendle, BenQi, SparkLend, Curvance, Fluid

**Chains:** Ethereum, Arbitrum, Polygon, Base, Optimism, Avalanche, BNB, Sonic, Linea, Mantle, Scroll, Gnosis, Ink, Unichain, Ronin, MegaETH, Monad

### 2. Compound V3 Absorb + Buy Collateral Bot (Profitable)
- Monitors all 28 Compound V3 markets across 10 chains
- Detects liquidatable positions via isLiquidatable() multicall
- Executes absorb() to seize collateral into protocol reserves
- Loops buyCollateral() to purchase seized assets at discount
- Swaps collateral back to base token via Uniswap V3
- **Result:** Successfully liquidated 38 positions on Unichain

### 3. Mispricing Detection System
- Compares on-chain oracle prices vs market prices (DeFiLlama, DEX)
- Identifies borrow attack vectors (oracle overvalues collateral)
- Identifies liquidation opportunities (oracle undervalues collateral)
- Covers: Aave, Compound, Venus, Euler, Dolomite, LayerBank, Fluid
- Real-time alerts with position details and profit estimates

### 4. Morpho Blue Liquidation Predator
- Monitors Morpho Blue vaults on Ethereum
- Calculates exact liquidation profit including gas
- Identified $3,534 opportunity (dry run — contract deployment pending)
- Flash loan integration for capital-free execution

### 5. Multi-Chain Execution Infrastructure
- 27 bots managed via PM2 on execution VPS
- Wallet management across 10+ chains
- Gas estimation and transaction optimization
- Automatic nonce management and retry logic

---

## Architecture Highlights

```
VPS1 (Execution - 12GB RAM)          VPS2 (Scanners - 30GB RAM)
├── 27 liquidation bots (PM2)        ├── 17 borrower scanners
├── Flash loan contracts              ├── 7 mispricing scanners  
├── Wallet + key management           ├── Event indexers (getLogs)
└── Transaction execution             └── HF batch checking (Multicall3)
```

**Key Design Decisions:**
- Separated scanning from execution for reliability
- Multicall3 for 50x RPC efficiency vs individual calls
- Resume-from-checkpoint for crash recovery
- Per-chain rate limiting to avoid RPC bans
- Modular protocol adapters (same HF check pattern, different ABIs)

---

## Relevant Experience For

- **DeFi Protocol Teams** — Risk monitoring, liquidation infrastructure, oracle integration
- **MEV/Trading Firms** — Multi-chain execution, latency optimization, opportunity detection
- **Security Auditors** — Deep protocol knowledge, attack vector identification
- **Infrastructure Companies** — RPC optimization, multi-chain indexing, real-time monitoring
- **Bug Bounty Programs** — Intimate knowledge of liquidation edge cases across 20+ protocols

---

## Bug Bounty Targets (Protocols I Know Deeply)

| Protocol | Bounty Program | Max Payout | My Edge |
|----------|---------------|------------|---------|
| Aave | Immunefi | $250K | Know V2/V3 liquidation flow, oracle integration, eMode |
| Compound | Immunefi | $150K | Know absorb/buyCollateral, reserve mechanics |
| Morpho | Immunefi | $100K | Know vault liquidation, oracle manipulation vectors |
| Euler | Immunefi | $200K | Know debt transfer liquidation, vault withdrawal issues |
| Venus | Immunefi | $100K | Know Comptroller, PER integration |

---

## Contact
- Wallet: 0xBaBF9877F06E5DCB19f7a633823ab1b3d45142b7
- GitHub: [add your GitHub]
- Email: [add your email]
- Telegram: [add your handle]

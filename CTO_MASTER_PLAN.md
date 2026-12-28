# CTO MASTER PLAN â€” BUILDING THE ORGANISM PROPERLY

## Philosophy
Every layer must be VERIFIED before the next layer depends on it.
No more "deploy and hope." Test every assumption.

---

## LAYER 0: INFRASTRUCTURE VERIFICATION
**Status: NEEDS TESTING**

Before anything else, confirm the VPS and wallet are operational.

### Tests Required:
| Test | Command/Check | Pass Criteria |
|------|---------------|---------------|
| VPS SSH | `ssh root@VPS_IP_REDACTED` | Connects in < 2s |
| Node.js | `node --version` on VPS | v22.x |
| PM2 | `pm2 list` on VPS | Shows processes |
| Disk | `df -h` | > 20GB free |
| RAM | `free -m` | > 2GB available |
| Wallet ETH (ARB) | ethers getBalance | > 0.01 ETH for gas |
| Wallet ETH (Base) | ethers getBalance | > 0.001 ETH |
| Wallet ETH (OP) | ethers getBalance | > 0.001 ETH |
| Wallet AVAX | ethers getBalance | > 0.1 AVAX |
| Wallet on Mantle | ethers getBalance | > 0.01 MNT |
| Wallet on Linea | ethers getBalance | > 0.01 ETH |
| Wallet on Sonic | ethers getBalance | > 0.1 S |
| Private key loads | ethers.Wallet(key) | Matches 0xBaBF... |

### Deliverable:
- `infra_health_check.mjs` â€” runs all above, prints PASS/FAIL for each
- Must run both locally AND on VPS

---

## LAYER 1: RPC CONNECTIVITY
**Status: NEEDS TESTING**

Every chain we operate on needs at least 2 working RPCs.

### Chains We Need:
| Chain | Chain ID | Primary RPC | Backup RPC | Status |
|-------|----------|-------------|------------|--------|
| Arbitrum | 42161 | ? | ? | UNKNOWN |
| Base | 8453 | ? | ? | UNKNOWN |
| Optimism | 10 | ? | ? | UNKNOWN |
| Avalanche | 43114 | ? | ? | UNKNOWN |
| Polygon | 137 | ? | ? | UNKNOWN |
| Ethereum | 1 | ? | ? | UNKNOWN |
| Linea | 59144 | ? | ? | UNKNOWN |
| Sonic | 146 | ? | ? | UNKNOWN |
| Mantle | 5000 | ? | ? | UNKNOWN |
| BSC | 56 | ? | ? | UNKNOWN |
| Scroll | 534352 | ? | ? | UNKNOWN |
| Ronin | 2020 | ? | ? | UNKNOWN |
| Unichain | 130 | ? | ? | UNKNOWN |
| Gnosis | 100 | ? | ? | UNKNOWN |
| Ink | 57073 | ? | ? | UNKNOWN |

### Tests Required:
| Test | Pass Criteria |
|------|---------------|
| eth_blockNumber | Returns current block |
| eth_getBalance(wallet) | Returns number |
| eth_call (multicall3) | Returns data |
| Response time | < 500ms |
| Rate limit test | 10 calls in 1 second without 429 |

### Deliverable:
- `rpc_health_check.mjs` â€” tests all RPCs, fills in the table above
- Outputs which RPCs are dead, slow, or rate-limited
- Sources RPCs from .env file (single source of truth)

---

## LAYER 2: BORROWER DATA VALIDATION
**Status: NEEDS TESTING**

550K addresses across 108 files. But are they:
- Valid addresses (checksummed)?
- Still active borrowers (not already liquidated/repaid)?
- In a format our scripts can read?

### Tests Required:
| Test | Pass Criteria |
|------|---------------|
| All files parse as JSON | 0 parse errors |
| All addresses are valid hex | ethers.isAddress() = true |
| No duplicates within a file | count === Set.size |
| File not empty | length > 0 |
| Sample check (10 random per file) | At least 80% still have debt > 0 on-chain |
| Total count matches expectation | ~550K total |

### Deliverable:
- `borrower_data_audit.mjs` â€” validates every JSON file
- Reports: total count, invalid addresses, empty files, duplicate rate
- Picks 10 random addresses per file, checks on-chain if they still have debt
- Outputs a DATA_QUALITY_REPORT.md

---

## LAYER 3: CONTRACT VERIFICATION
**Status: NEEDS TESTING**

27+ contracts deployed. But do they still work?

### Contracts to Verify:
| Protocol | Chain | Address | Check |
|----------|-------|---------|-------|
| Aave ARB | ARB | from bot config | owner() == our wallet |
| Aave AVAX Balancer | AVAX | 0x359a47C5... | owner() == our wallet |
| Aave Base | Base | from bot config | owner() == our wallet |
| Aave OP | OP | from bot config | owner() == our wallet |
| Aave Polygon | Polygon | from bot config | owner() == our wallet |
| Aave Ink | Ink | from bot config | owner() == our wallet |
| Aave Gnosis | Gnosis | from bot config | owner() == our wallet |
| LayerBank Linea | Linea | 0xb93A64... | owner() == our wallet |
| Euler Sonic | Sonic | 0xdD96F4... | has bytecode |
| Silo Sonic | Sonic | 0x0E2715... | has bytecode |
| Lendle Mantle | Mantle | 0xD58A84... | has bytecode |
| Moonwell Base | Base | 0x50B7e3... | has bytecode |
| Venus BSC | BSC | 0x52f11F... | has bytecode |
| Morpho Base | Base | from config | has bytecode |
| Morpho ARB | ARB | from config | has bytecode |
| Morpho OP | OP | from config | has bytecode |
| CompoundV2 | ETH | from config | has bytecode |
| Curvance | ? | from config | has bytecode |
| BSC Arb | BSC | from config | has bytecode |
| Kinza | BSC | 0xE59E05... | has bytecode |
| Lista | BSC | 0x930633... | has bytecode |
| Benqi | AVAX | 0x115d3d... | has bytecode |

### Tests Required:
| Test | Pass Criteria |
|------|---------------|
| Has bytecode | eth_getCode != '0x' |
| Owner matches | owner() == 0xBaBF... |
| Not paused (if applicable) | paused() == false |
| Static call liquidate with dummy data | Reverts with known error (not "invalid opcode") |

### Deliverable:
- `contract_health_check.mjs` â€” verifies all contracts
- Reports: alive/dead, owner correct, callable

---

## LAYER 4: FLASH LOAN SOURCE VERIFICATION
**Status: NEEDS TESTING**

This is where previous bots FAILED. They found liquidatable positions but couldn't get the flash loan.

### Flash Loan Sources Per Chain:
| Chain | Source | Pool/Vault Address | Check |
|-------|--------|-------------------|-------|
| ARB | Balancer V2 | Vault | has token liquidity |
| ARB | Aave V3 Pool | Pool | flashLoanSimple available |
| ARB | Uniswap V3 | Pools | flash() available |
| Base | Aave V3 Pool | Pool | flashLoanSimple |
| Base | Uniswap V3 | Pools | flash() |
| Base | Aerodrome | Pools | available |
| OP | Balancer V2 | Vault | has liquidity |
| OP | Aave V3 Pool | Pool | flashLoanSimple |
| AVAX | Balancer V2 | Vault | has liquidity |
| AVAX | Aave V3 | Pool | flashLoanSimple |
| Linea | Aave V3 | Pool | flashLoanSimple |
| Linea | SyncSwap | Pools | flash available |
| Sonic | ? | ? | NEEDS RESEARCH |
| Mantle | ? | ? | NEEDS RESEARCH |
| BSC | PancakeSwap V3 | Pools | flash() |

### Tests Required:
| Test | Pass Criteria |
|------|---------------|
| Pool has > $10K of token we need | Balance check |
| Flash loan fee is < 0.1% | feeRate check |
| Can do flash loan of $1000 equivalent | Static call succeeds OR known revert |
| Fallback source available if primary dry | At least 2 sources per chain |

### Deliverable:
- `flashloan_source_check.mjs` â€” per chain, per token, verifies liquidity
- Maps: token â†’ best flash source â†’ backup source
- Outputs FLASH_LOAN_MAP.json

---

## LAYER 5: SWAP ROUTE VERIFICATION
**Status: NEEDS TESTING**

After liquidation, you receive collateral token. You MUST swap it back to repay the flash loan.
If the swap route is broken, you lose money.

### Key Pairs Needed:
| Collateral Received | Must Swap To | Chain | DEX |
|--------------------|--------------| ------|-----|
| WETH | USDC | ARB, Base, OP | Uniswap V3 |
| wstETH | WETH | ARB, Base, OP | Uniswap V3 / Balancer |
| weETH | WETH | ARB, Base | Uniswap V3 |
| WBTC | USDC | ARB, Base | Uniswap V3 |
| WAVAX | USDC | AVAX | TraderJoe |
| sAVAX | WAVAX | AVAX | TraderJoe |
| WMATIC/POL | USDC | Polygon | QuickSwap |
| wrsETH | WETH | Linea | Various |
| S (Sonic native) | USDC | Sonic | Shadow/SpookySwap |
| MNT | USDC | Mantle | Agni/FusionX |
| BNB | USDC | BSC | PancakeSwap |

### Tests Required:
| Test | Pass Criteria |
|------|---------------|
| Quote $1000 swap | Returns valid amount |
| Slippage < 2% for $1000 | Price impact acceptable |
| Pool has > $50K liquidity | Not a dead pool |
| Route confirmed on-chain | quoterV2 or similar |

### Deliverable:
- `swap_route_check.mjs` â€” tests all key pairs
- Reports: which pairs work, which are illiquid, max safe swap size
- Outputs SWAP_ROUTES.json

---

## LAYER 6: HEALTH FACTOR CALCULATION VERIFICATION
**Status: NEEDS TESTING**

The core question: does our code calculate HF correctly?

### Tests Required:
| Test | Pass Criteria |
|------|---------------|
| Pick 5 known-liquidatable positions from blockchain history | Our calc says HF < 1.0 |
| Pick 5 known-safe positions | Our calc says HF > 1.0 |
| Cross-reference with protocol UI | HF matches within 0.01 |
| Edge cases: e-mode, isolation mode | Handled correctly |
| Oracle prices match on-chain | Our price == pool oracle price |

### Deliverable:
- `hf_calculation_test.mjs` â€” verifies our HF math against known positions
- Must pass 100% before any bot goes live

---

## LAYER 7: END-TO-END SIMULATION
**Status: NOT STARTED**

Simulate the entire flow WITHOUT sending real transactions.

### Flow:
1. Load borrowers from JSON
2. Check HF via multicall (batch of 100)
3. If HF < 1.0 found:
   - Determine collateral token and debt token
   - Check flash loan source has liquidity
   - Check swap route is valid
   - Calculate expected profit (collateral * bonus - gas - flash fee)
   - If profit > $5: LOG "WOULD EXECUTE"
4. Report timing, success rate, errors

### Deliverable:
- `e2e_simulation.mjs` â€” full dry run for each protocol
- Must complete without crashes for 1 hour straight
- Must correctly identify the "no liquidatable positions" state (market clean)

---

## LAYER 8: EXECUTION ENGINE
**Status: NOT STARTED**

Only after Layers 0-7 pass, build the executor.

### Requirements:
- Single unified executor pattern for all protocols
- Nonce management (avoid stuck txs)
- Gas estimation with 20% buffer
- Retry logic (1 retry on revert, then skip)
- Telegram alert on every execution attempt
- Profit accounting (log every tx: gas cost, received amount, net profit)

---

## LAYER 9: MONITORING & ALERTING
**Status: NOT STARTED**

### Requirements:
- Telegram bot: REDACTED_TELEGRAM_TOKEN / Chat: 939666758
- Alert on: opportunity found, execution success, execution fail, bot crash, RPC down
- Daily summary: positions checked, opportunities found, profit/loss
- Watchdog: restart crashed bots automatically (PM2 handles this)

---

## EXECUTION ORDER FOR INSTANCES

### This Instance (NOW):
- Build Layer 0: `infra_health_check.mjs`
- Build Layer 1: `rpc_health_check.mjs`
- Build Layer 2: `borrower_data_audit.mjs`

### Instance 2:
- Build Layer 3: `contract_health_check.mjs`
- Build Layer 4: `flashloan_source_check.mjs`

### Instance 3:
- Build Layer 5: `swap_route_check.mjs`
- Build Layer 6: `hf_calculation_test.mjs`

### Instance 4:
- Build Layer 7: `e2e_simulation.mjs` (Compound V3 first â€” no flash loan needed)
- Build Layer 8: Executor for Compound V3

### Instance 5:
- Repeat Layers 7-8 for LayerBank, Euler, Silo, Lendle
- Build Layer 9: Monitoring

---

## SINGLE SOURCE OF TRUTH

All configuration lives in ONE file: `organism.config.mjs`

```javascript
export const CONFIG = {
  wallet: '0xBaBF9877F06E5DCB19f7a633823ab1b3d45142b7',
  telegram: { token: 'REDACTED_TELEGRAM_TOKEN', chat: '939666758' },
  vps: { ip: 'VPS_IP_REDACTED', user: 'root' },
  
  chains: {
    arbitrum:  { id: 42161,  rpcs: [], gasToken: 'ETH', minGas: 0.01 },
    base:     { id: 8453,   rpcs: [], gasToken: 'ETH', minGas: 0.001 },
    optimism: { id: 10,     rpcs: [], gasToken: 'ETH', minGas: 0.001 },
    avalanche:{ id: 43114,  rpcs: [], gasToken: 'AVAX', minGas: 0.1 },
    polygon:  { id: 137,    rpcs: [], gasToken: 'POL', minGas: 1 },
    ethereum: { id: 1,      rpcs: [], gasToken: 'ETH', minGas: 0.01 },
    linea:    { id: 59144,  rpcs: [], gasToken: 'ETH', minGas: 0.01 },
    sonic:    { id: 146,    rpcs: [], gasToken: 'S', minGas: 1 },
    mantle:   { id: 5000,   rpcs: [], gasToken: 'MNT', minGas: 0.5 },
    bsc:      { id: 56,     rpcs: [], gasToken: 'BNB', minGas: 0.005 },
    scroll:   { id: 534352, rpcs: [], gasToken: 'ETH', minGas: 0.001 },
    ronin:    { id: 2020,   rpcs: [], gasToken: 'RON', minGas: 1 },
    unichain: { id: 130,    rpcs: [], gasToken: 'ETH', minGas: 0.001 },
    gnosis:   { id: 100,    rpcs: [], gasToken: 'xDAI', minGas: 0.5 },
    ink:      { id: 57073,  rpcs: [], gasToken: 'ETH', minGas: 0.001 },
  },
  
  contracts: {
    aave_arb: { address: '', chain: 'arbitrum' },
    aave_avax: { address: '0x359a47C568907660d7F11fb2C6c04CaD117adf93', chain: 'avalanche' },
    aave_base: { address: '', chain: 'base' },
    aave_op: { address: '', chain: 'optimism' },
    aave_polygon: { address: '', chain: 'polygon' },
    aave_ink: { address: '', chain: 'ink' },
    aave_gnosis: { address: '', chain: 'gnosis' },
    layerbank_linea: { address: '0xb93A64b5EB4b3a8573fE12F3741f99DEf4a8251A', chain: 'linea' },
    euler_sonic: { address: '0xdD96F4', chain: 'sonic' },
    silo_sonic: { address: '0x0E2715', chain: 'sonic' },
    lendle_mantle: { address: '0xD58A84', chain: 'mantle' },
    moonwell_base: { address: '0x50B7e3', chain: 'base' },
    venus_bsc: { address: '0x52f11F', chain: 'bsc' },
    kinza_bsc: { address: '0xE59E05', chain: 'bsc' },
    lista_bsc: { address: '0x930633', chain: 'bsc' },
    benqi_avax: { address: '0x115d3d', chain: 'avalanche' },
  },
  
  borrowerFiles: {
    // Populated by Layer 2 audit
  },
  
  flashLoanSources: {
    // Populated by Layer 4 check
  },
  
  swapRoutes: {
    // Populated by Layer 5 check  
  }
};
```

---

## SUCCESS CRITERIA

The organism is "alive" when:
1. âœ… All Layer 0-1 checks pass (infra + RPCs working)
2. âœ… Borrower data validated (Layer 2)
3. âœ… At least 5 contracts verified alive (Layer 3)
4. âœ… Flash loan sources mapped (Layer 4)
5. âœ… Key swap routes confirmed (Layer 5)
6. âœ… HF calculation verified against known positions (Layer 6)
7. âœ… E2E simulation completes without crash for 1 hour (Layer 7)
8. âœ… First successful execution on testnet or tiny real position (Layer 8)
9. âœ… Telegram alerts working (Layer 9)

Only THEN do we scale to all protocols.

---

## ANTI-PATTERNS TO AVOID

1. âŒ Don't write 10 bots that all fail silently
2. âŒ Don't deploy without testing locally first
3. âŒ Don't assume RPCs work â€” verify every session
4. âŒ Don't assume flash loan pools have liquidity â€” check before execution
5. âŒ Don't hardcode RPCs â€” use config file
6. âŒ Don't skip error handling â€” every failure must produce a useful log
7. âŒ Don't run all protocols at once â€” prove one works end-to-end, then replicate

---

## CURRENT SESSION TASK

Build and run Layers 0, 1, and 2 verification scripts.
These will tell us EXACTLY what's broken and what's working.

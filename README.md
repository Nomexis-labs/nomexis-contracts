# Nomexis Contracts

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
[![Solidity](https://img.shields.io/badge/Solidity-^0.8.0-363636.svg)](https://soliditylang.org/)
[![Hardhat](https://img.shields.io/badge/Hardhat-2.0-yellow.svg)](https://hardhat.org/)

**Smart contracts for the Nomexis perpetual derivatives venue.**

> ⚠️ **Fork Notice**: This repository is based on [Perpetual Protocol Curie](https://github.com/perpetual-protocol/perp-curie-contract) and is licensed under GPL-3.0.

## Overview

Nomexis Contracts implement perpetual futures market mechanics for institutional participants on Canton Network.

## Attribution

This project contains code derived from:

- **Perpetual Protocol** — [github.com/perpetual-protocol/perp-curie-contract](https://github.com/perpetual-protocol/perp-curie-contract)
- **License**: GNU General Public License v3.0
- **Modifications by**: Nomexis Labs

### What We Modified

- Deployment configuration for Canton Network
- Risk parameter calibration
- Oracle integration choices
- Market configuration

See [CHANGES.md](./CHANGES.md) for detailed modifications.

## Architecture

```
Core Contracts
├── ClearingHouse.sol      # Main trading logic
├── MarketRegistry.sol     # Market configuration
├── Vault.sol              # Collateral management
├── OrderBook.sol          # Order matching
└── Exchange.sol           # Settlement

Supporting Contracts
├── CollateralManager.sol  # Multi-collateral support
├── InsuranceFund.sol      # Protocol insurance
└── DelegateApproval.sol   # Account delegation
```

## Tech Stack

- Solidity ^0.8.0
- Hardhat
- TypeScript
- Ethers.js

## Development

### Prerequisites

- Node.js 18+
- pnpm

### Setup

```bash
git clone https://github.com/Nomexis-labs/nomexis-contracts.git
cd nomexis-contracts
pnpm install
```

### Compile

```bash
npx hardhat compile
```

### Test

```bash
npx hardhat test
```

### Deploy

```bash
npx hardhat run scripts/deploy.ts --network canton
```

## Configuration

Key parameters in `hardhat.config.ts`:

- `INITIAL_MARGIN_RATIO` — Minimum collateral ratio
- `MAINTENANCE_MARGIN_RATIO` — Liquidation threshold
- `LIQUIDATION_PENALTY` — Penalty for liquidated positions
- `PROTOCOL_FEE` — Trading fee rate

## Security

- Audited by [auditor name] (if applicable)
- Bug bounty program: [link]

**⚠️ These contracts have not been audited yet. Use at your own risk.**

## License

GNU General Public License v3.0 — see [LICENSE](./LICENSE).

This means:
- ✅ You can use, modify, and distribute
- ✅ You must keep the source code open
- ✅ You must preserve the GPL license

## Related Repositories

- [nomexis-oracle](https://github.com/Nomexis-labs/nomexis-oracle) — Price feed contracts
- [nomexis-web](https://github.com/Nomexis-labs/nomexis-web) — Trading frontend

---

Built for the [Canton Network](https://canton.network) ecosystem.
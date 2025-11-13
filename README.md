# Lido V3 Bug Bounty Competition

This repository contains the setup for analyzing the Lido V3 bug bounty competition on Immunefi.

## Competition Details

- **Competition Page**: [Lido V3 Bug Bounty on Immunefi](https://immunefi.com/audit-competition/lido-v3-bug-bounty-competition/information/)
- **Version**: v3.0.0-rc.4
- **Total Assets in Scope**: 30 smart contracts

## Repository Structure

```
.
├── lido-core/              # Git submodule: lidofinance/core@v3.0.0-rc.4
│   └── contracts/          # Smart contracts in scope
├── test-poc.sh             # POC test script
└── README.md               # This file
```

## Scope Summary

### Smart Contracts (30 total)

**Core Protocol:**
- Lido.sol, wstETH.sol, LidoLocator.sol
- StakingRouter.sol, Accounting.sol
- Burner.sol, WithdrawalVault.sol

**V3 Components:**
- VaultHub.sol, VaultFactory.sol, StakingVault.sol
- PredepositGuarantee.sol
- ValidatorExitDelayVerifier.sol
- TriggerableWithdrawalsGateway.sol

**Oracle Systems:**
- AccountingOracle.sol
- ValidatorsExitBusOracle.sol
- LazyOracle.sol
- HashConsensus.sol (2 instances)
- OracleReportSanityChecker.sol
- OracleDaemonConfig.sol

**Additional:**
- DepositSecurityModule.sol
- EIP712StETH.sol
- WithdrawalQueueERC721.sol
- MinFirstAllocationStrategy.sol
- And more...

### Source Repositories

- **Smart Contracts**: https://github.com/lidofinance/core/releases/tag/v3.0.0-rc.4
- **Oracle**: https://github.com/lidofinance/lido-oracle/releases/tag/7.0.0-beta.3

## Running the POC

The `test-poc.sh` script demonstrates expected behavior by:

1. Checking Node.js version
2. Enabling Corepack
3. Installing dependencies with Yarn
4. Compiling all smart contracts
5. Running linters and type checking
6. Executing unit tests

### Quick Start

Run the POC test script:

```bash
./test-poc.sh
```

### Manual Testing

Navigate to the `lido-core` submodule:

```bash
cd lido-core
```

Install dependencies:

```bash
corepack enable
yarn install
```

Compile contracts:

```bash
yarn compile
```

Run tests:

```bash
# Unit tests
yarn test

# Integration tests (requires forking mainnet)
yarn test:integration

# Linters
yarn lint

# Type checking
yarn typecheck
```

## Important Notes

- **Insights are OUT OF SCOPE**
- No duplicate submissions
- Testing must use **local forks only** (no mainnet/testnet testing)
- Deployed on Ethereum Hoodi Testnet (chainId: 560048) and Ethereum Mainnet (chainId: 1)

## Requirements

- Node.js >= 22
- Yarn 4.9.2 (via corepack)
- Git with submodule support

## License

See individual repositories for licensing information.

# Smart contracts deployed

### About this repository

It reflects my progression deploying smart contracts of DeFi primitives, upgradeable proxies, NFTs, and identity-based protocols, with deployments spanning Ethereum testnets, Arbitrum, Monad, Stellar and World Chain Mainnet.

It is split in two parts: **Projects** are protocols I designed and built myself, and **Learning** is course and tutorial work that I followed and deployed along the way.

## Projects

### Watcher (formerly LockFi)

A behavioral security layer for self-custody wallets: it watches withdrawals, detects suspicious patterns on-chain and puts them in a delay queue, so the owner can cancel or redirect funds before they leave. It started as LockFi, winner of the Monad Hackathon São Paulo 2026, and was later renamed Watcher.

- **Source:** [watcher](https://github.com/leticarolina/watcher)
- **Tests:** 126 Foundry tests, including fuzz tests and 8 invariants

| Version | Contract | Network | Address | Purpose | Deployed |
|---|---|---|---|---|---|
| Watcher v2.1 (live) | Watcher | Sepolia (testnet) | [0x5777...cD8a](https://sepolia.etherscan.io/address/0x5777D32B8Daf4624776CBBc1C7A0dD403Cd5cD8a) | Ledger removed, adjustable thresholds, ERC-20 support instead of native ETH | 08 November 2026 |
| Watcher (ETHGlobal version) | Watcher | Sepolia (testnet) | [0x4dB4...3CDb](https://sepolia.etherscan.io/address/0x4dB4243Fd93e328C5568B3521d27C2c927733CDb) | LockFi rebranded to Watcher and rebuilt for ETHGlobal with Ledger integration | 13 September 2026 |
| LockFi v2 | Security Vault | Monad (testnet) | [0x0919...b5d8](https://testnet.monadscan.com/address/0x0919Df3678039BCe59abdD19D7bf9e7D1b7eb5d8) | New security behavior enforcement, post-hackathon improvements | 02 April 2026 |
| LockFi v1 (hackathon winner) | Security Vault | Monad (testnet) | [0x31b3...8e70](https://testnet.monadscan.com/address/0x31b36930BdFe07f4366379De4CFeAEF528Ce8e70) | Wallet vault that delays suspicious withdrawals | 22 March 2026 |

### Human Bond

A protocol where two World ID verified humans form an on-chain bond, recorded with soulbound NFTs and rewarded over time with a TIME token. It started at an ETHGlobal hackathon and now runs on World Chain mainnet as an upgradeable (UUPS) protocol.

- **Source:** [worldid-humanbond-protocol](https://github.com/leticarolina/worldid-humanbond-protocol)
- **Tests:** 141 Foundry unit and integration tests

| Version | Contract | Network | Address | Purpose | Deployed |
|---|---|---|---|---|---|
| v3 (live) | HumanBond Proxy (Core Engine) | World Chain (mainnet) | [0xc148...2A93](https://worldscan.org/address/0xc14803e47D19eD0F305E16d462d97c6d4D2a2A93) | UUPS proxy (ERC-1967) that users interact with | 22 May 2026 |
| v3 (live) | HumanBond Implementation 1 | World Chain (mainnet) | [0x38b9...e814](https://worldscan.org/address/0x38b9f58fBF0Fd242d12512fC98e8a53e64c8e814) | Logic contract behind the proxy | 22 May 2026 |
| v3 (live) | BondNFT (Soulbound) | World Chain (mainnet) | [0x2686...b9dc](https://worldscan.org/address/0x26860bC82B257ed139e33bC6BB185d748aB7b9dc) | Non-transferable NFT proving a bond between two verified humans | 22 May 2026 |
| v3 (live) | MilestoneNFT (Soulbound) | World Chain (mainnet) | [0xA98F...D3E0](https://worldscan.org/address/0xA98F4B954009559335085B36f1024A165024D3E0) | Non-transferable milestone badges | 22 May 2026 |
| v3 (live) | TIME Token | World Chain (mainnet) | [0x65E4...864f](https://worldscan.org/address/0x65E4d2C637C1adf1a92839D91DB8bE1e63EE864f) | Reward token earned over time while bonded | 22 May 2026 |
| v2 | HumanBond | World Chain (mainnet) | [0xB3cb...5A63](https://worldscan.org/address/0xB3cbCB0294995FE1aCD7187B94aEDBD4555c5A63) | Core engine of the bond protocol | 17 December 2025 |
| v2 | Vow Dynamic NFT | World Chain (mainnet) | [0x8c64...9F22](https://worldscan.org/token/0x8c64c304854F9284ddb976918dF37Bd4f5949F22) | Dynamic NFT representing a couple's vow | 17 December 2025 |
| v2 | Milestone NFT (upgradeable, IPFS) | World Chain (mainnet) | [0x566c...06f5](https://worldscan.org/address/0x566c4a366625F08A714dd092f8bD2F0E86f906f5) | Milestone badges with metadata on IPFS | 17 December 2025 |
| v2 | TIME ERC-20 Token | World Chain (mainnet) | [0x39e6...169a](https://worldscan.org/token/0x39e629681a9db65D9352961d8dCD4C96C4A1169a) | Reward token earned over time while bonded | 17 December 2025 |
| Hackathon | Human Bond | Sepolia (testnet) | [0x347e...da0b](https://sepolia.etherscan.io/address/0x347ec09dcee2a562ebcb15df84e396757720da0b) | ETHGlobal hackathon version of the bond protocol core | 23 November 2025 |
| Hackathon | Vow NFT | Sepolia (testnet) | [0x7aa5...a177](https://sepolia.etherscan.io/token/0x7aa5acfbc1c08ed3682734572aafff3faea6a177) | ETHGlobal hackathon version of the vow NFT | 23 November 2025 |
| Hackathon | Milestone NFT | Sepolia (testnet) | [0x4189...77d5](https://sepolia.etherscan.io/address/0x4189720b85a568049183d7dc05713ff016f377d5) | ETHGlobal hackathon version of the milestone NFT | 23 November 2025 |

### Watchdog

On-chain spending guardrails for AI agent payments on Stellar (Soroban): the limits are enforced by the contract that holds the funds, not by an off-chain service. Built for a Stellar agents hackathon.

- **Source:** [watchdog](https://github.com/leticarolina/watchdog)
- **Tests:** 24 Rust unit tests

| Version | Contract | Network | Address | Purpose | Deployed |
|---|---|---|---|---|---|
| v2 (live) | Watchdog | Stellar (testnet) | [CBA2LX...RBT2](https://stellar.expert/explorer/testnet/contract/CBA2LXX3FZ5TN5HHVGSJ47AUF3ZCLS6NG6AKE2ZZEHC5LEJQLJU6RBT2) | Custody version: the contract holds the funds and enforces the spending limits itself | 04 August 2026 |
| v1 (hackathon) | Watchdog | Stellar (testnet) | [CDK4XF...7DVH](https://stellar.expert/explorer/testnet/contract/CDK4XFYOHDCJTRXNM4I56ZYUEVLQIRLRLOT7R6XRRYSGPBTGXXSB7DVH) | Stellar agents hackathon: On-chain spending limits for AI agents | 04 April 2026 |

## Learning

Contracts I built and deployed while following courses and tutorials, in the order I deployed them.

| # | Topic | Contract | Network | Address | Purpose | Deployed |
|---|---|---|---|---|---|---|
| 1 | Basics | Storage Contract | Sepolia (testnet) | [0xd9ce...7ba3](https://sepolia.etherscan.io/address/0xd9ce713cbdeac9515701743b6857fc13b0757ba3) | My first deployed contract: stores and retrieves a value | 27 October 2024 |
| 2 | Basics | Simple Storage (verified) | Sepolia (testnet) | [0xd730...fde9](https://sepolia.etherscan.io/address/0xd730ea341f990900cc5f55ac510d02ae608efde9) | Verified version of the storage contract | 01 December 2024 |
| 3 | FundMe | FundMe | Sepolia (testnet) | [0x933b...60bb](https://sepolia.etherscan.io/address/0x933b20396aa6214a5795cdb0b13aef7c4cf160bb) | Crowdfunding contract that enforces a USD minimum using a Chainlink price feed | 18 January 2025 |
| 4 | Raffle | Raffle | Sepolia (testnet) | [0xdB9E...Dbfa](https://sepolia.etherscan.io/address/0xdB9ED786cAF806b929C52eDC18a350eDAB9ADbfa) | Automated lottery using Chainlink VRF for randomness and Chainlink Automation | 21 August 2025 |
| 5 | FundMe | FundMe | Arbitrum One (mainnet) | [0x3d82...fb4c](https://arbiscan.io/address/0x3d821dbb71cea84cf163d68bbfb56ceb7833fb4c) | Same FundMe contract, deployed to mainnet | 30 August 2025 |
| 6 | AZD Stablecoin | AZD Stablecoin | Sepolia (testnet) | [0x8cA1...157f](https://sepolia.etherscan.io/token/0x8cA1a0E543b8C02B29e5e9C3f7EC18EEb82b157f) | Overcollateralized, USD-pegged ERC-20 stablecoin | 08 October 2025 |
| 7 | AZD Stablecoin | AZD Engine | Sepolia (testnet) | [0xF525...25A4](https://sepolia.etherscan.io/address/0xF525ff53e1a384eBFe58b5F4E11FD82721DD25A4) | Handles collateral deposits, minting, redemption and liquidations | 08 October 2025 |
| 8 | Upgradeable Proxy | Proxy Upgradeable Contract | Sepolia (testnet) | [0x096d...e36c](https://sepolia.etherscan.io/address/0x096de44916a641f67f168475ea706a8d3053e36c) | ERC-1967 proxy that delegates calls to the current implementation | 30 October 2025 |
| 9 | Upgradeable Proxy | Box v1 | Sepolia (testnet) | [0x80d7...152a](https://sepolia.etherscan.io/address/0x80d719b1cc722444a8b86108a41cdd1e8cbe152a) | Implementation #1 of the upgradeable proxy | 30 October 2025 |
| 10 | Upgradeable Proxy | Box v2 | Sepolia (testnet) | [0xe7eb...a35b](https://sepolia.etherscan.io/address/0xe7eb93867bd798454c1d1274d5b1f638e6c8a35b) | Implementation #2, the upgrade target | 30 October 2025 |
| 11 | NFTs | Basic NFT Leticia Azevedo | Sepolia (testnet) | [0x79af...18bb](https://sepolia.etherscan.io/address/0x79afaf6b21c00e4f244e7533749c406aea0318bb) | ERC-721 with metadata on IPFS | 11 November 2025 |
| 12 | NFTs | Mood NFT (IPFS) | Sepolia (testnet) | [0x430c...8270](https://sepolia.etherscan.io/address/0x430c13110052a6e203b4a9f57d22ec4a02678270) | Dynamic NFT whose image changes with its mood | 12 November 2025 |
| 13 | UUPS Practice | PracticeV1 Proxy | Sepolia (testnet) | [0x401f...396E](https://sepolia.etherscan.io/address/0x401f37F60fCB99072E2d010D9272441De947396E) | UUPS upgradeable proxy | 12 May 2026 |
| 14 | UUPS Practice | PracticeV1 | Sepolia (testnet) | [0x300D...5B55](https://sepolia.etherscan.io/address/0x300D26BBDE390e296dbE556266B2b5fBE9e15B55) | Implementation #1 | 12 May 2026 |
| 15 | UUPS Practice | PracticeV2 | Sepolia (testnet) | [0x0B86...2fB9](https://sepolia.etherscan.io/address/0x0B86eC312faC270E237D4e375476DF0f7c472fB9) | Implementation #2, the upgrade target | 12 May 2026 |

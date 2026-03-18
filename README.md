# Veil Labs

A privacy-focused execution layer for cross-chain swaps, capital distribution, and anonymous transaction routing — built for **BNB Smart Chain (BSC)** and multi-chain ecosystems.

## Technology Stack

- **Blockchain**: BNB Smart Chain + EVM-compatible chains + cross-chain infrastructure  
- **Execution Layer**: API-based routing engine (no smart contracts required)  
- **Backend**: Node.js, Go, BullMQ (Redis queue system)  
- **Frontend**: React / Next.js + modern Web3 libraries  
- **Infrastructure**: Distributed workers, external liquidity providers, real-time tracking system  

## Supported Networks

- **BNB Smart Chain Mainnet** (Chain ID: 56)  
- **Ethereum Mainnet** (Chain ID: 1)  
- **Multi-chain support via integrated liquidity providers**  
- *(Additional networks supported dynamically via API routing)*  

## API Endpoints

**Base URL:** https://trade.veillabs.app/api

| Category | Endpoint | Description |
|----------|----------|-------------|
| **Market Data** | `/currencies` | Retrieve supported tokens and networks |
|  | `/pairs/[ticker]/[network]` | Get available trading pairs |
|  | `/estimates` | Get swap output estimation |
|  | `/ranges` | Get min/max swap limits |
| **Private Swap** | `/exchanges` | Create a private cross-chain swap |
|  | `/exchanges/[id]` | Get swap status |
| **Private Seed** | `/seed/create` | Create multi-destination distribution |
|  | `/seed/status/[id]` | Track distribution execution |
| **Proxy Transfer** | `/transfer` | Single wallet obfuscation transfer (requires SenderKey for local signing) |
|  | `/transfer/multi` | Multi-destination proxy transfer (requires SenderKey) |
| **Tracking** | `/tracking/[id]` | Universal transaction tracking |
| **Analytics** | `/volume` | Platform volume statistics |

## Features

- **Private Cross-Chain Swaps**  
  Execute swaps across chains with no visible on-chain linkage between source and destination.

- **Private Seed Distribution (1 → Many)**  
  Split and distribute capital across multiple wallets with configurable allocation and asset routing.

- **Execution-Layer Privacy**  
  Multi-hop routing, behavioral obfuscation, and asynchronous processing — not just surface-level masking.

- **Proxy Transfer System**  
  Break wallet history links using isolated execution workers and distributed transaction flows.

- **No KYC / No Account Model**  
  Fully stateless architecture with no identity tracking or user accounts.

- **Real-Time Tracking Abstraction**  
  Unified tracking system for swaps and distributions with clear lifecycle states.

- **Queue-Based Scalable Architecture**  
  Built on BullMQ + Redis for asynchronous processing, reliability, and high throughput.

- **BNB-Based Settlement Layer**  
  Internal routing leverages BNB (BSC) as a base liquidity layer for efficient distribution.

- **API-First Infrastructure**  
  Designed for seamless integration with dApps, wallets, bots, and institutional systems.

## Architecture Overview

Veil Labs operates as a modular execution stack:

- **API Layer** → Handles request orchestration and validation  
- **Worker Layer** → Executes routing, swaps, and distribution asynchronously  
- **Liquidity Layer** → External providers for swaps and cross-chain bridging  
- **Tracking Layer** → Unified system for monitoring transaction states  

All heavy processes are handled off-chain via distributed workers, ensuring:
- Non-blocking API performance  
- High scalability  
- Enhanced privacy through execution fragmentation  

## Use Cases

- Private asset rotation across chains  
- Anonymous treasury management  
- Token distribution for DAOs and funds  
- Anti-clustering transaction execution  
- Privacy-preserving DeFi interactions  

## Access

- **Website**: https://www.veillabs.app/  
- **Platform (DApp)**: https://trade.veillabs.app/  
- **Telegram Bot**: https://t.me/veillabs_bot  
- **Documentation**: https://docs.veillabs.app/  

## Summary

Veil Labs is not a traditional DeFi protocol.

It is a **privacy execution infrastructure** — enabling users and systems to move capital across chains without exposing behavioral identity on-chain.

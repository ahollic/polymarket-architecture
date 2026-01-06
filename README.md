# Polymarket Technical Architecture Guide

[English](README.md) | [中文](docs/zh-CN/POLYMARKET_ARCHITECTURE.md)

> A comprehensive technical guide to understanding Polymarket's architecture, trading mechanisms, and smart contract ecosystem.

## About This Guide

This documentation provides an in-depth technical explanation of how Polymarket works, covering:

- **System Architecture**: Hybrid decentralized design using CLOB and CTF protocols
- **Core Concepts**: Conditional tokens, YES/NO markets, and Condition IDs
- **Trading Mechanics**: Order matching, split/merge operations, and arbitrage
- **Smart Contracts**: CTF Core, Exchange contracts, and direct contract interaction
- **API Integration**: CLOB API, Data API, and development examples
- **Advanced Topics**: Gnosis Safe integration, market settlement, and UMA oracle

## Quick Links

| Document | Description |
|----------|-------------|
| [Full Documentation (EN)](docs/en/POLYMARKET_ARCHITECTURE.md) | Complete technical guide in English |
| [完整文档 (中文)](docs/zh-CN/POLYMARKET_ARCHITECTURE.md) | 完整技术指南（中文版）|

## Table of Contents

1. [System Overview](#1-system-overview) - Ecosystem architecture and core components
2. [Core Concepts](#2-core-concepts) - CTF protocol, ERC-1155, and token mechanics
3. [Token Operations](#3-token-operations) - Split/merge and trading methods
4. [Market Settlement](#4-market-settlement) - Oracle resolution and token redemption
5. [Technical Architecture](#5-technical-architecture) - Three-layer design and network topology
6. [Trading Flow](#6-trading-flow) - Complete transaction lifecycle
7. [API Interfaces](#7-api-interfaces) - CLOB and Data API reference
8. [Smart Contracts](#8-smart-contracts) - Contract addresses and interaction patterns
9. [Development Guide](#9-development-guide) - Code examples and best practices
10. [Advanced Topics](#10-advanced-topics) - Gnosis Safe and gas optimization

## Getting Started

### What is Polymarket?

Polymarket is the world's largest decentralized prediction market platform, built on **Polygon** with a hybrid architecture combining:

- **CLOB (Central Limit Order Book)** - Off-chain order matching engine
- **CTF (Conditional Token Framework)** - On-chain token protocol (ERC-1155)
- **UMA Oracle** - Decentralized result determination

### Key Concepts

```
USDC ──► CTF Token ──► Conditional Tokens (YES/NO) ──► Trade/Redeem
```

Each binary prediction market has two outcome tokens:
- **YES Token** - Pays $1.00 if the outcome occurs
- **NO Token** - Pays $1.00 if the outcome doesn't occur
- **Price Relationship**: YES + NO = $1.00 (maintained by arbitrage)

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    Application Layer                         │
│  • Web Frontend (React)  • Mobile  • Third-party Apps       │
├─────────────────────────────────────────────────────────────┤
│                      Service Layer                           │
│  CLOB API  │  Data API  │  Gamma API                         │
├─────────────────────────────────────────────────────────────┤
│                      Protocol Layer                          │
│  CTF Exchange  │  CTF Core  │  USDC Token                    │
└─────────────────────────────────────────────────────────────┘
```

## For Developers

### Prerequisites

```bash
npm install @polymarket/clob-client ethers
```

### Quick Example

```typescript
import { ClobClient } from '@polymarket/clob-client';
import { ethers } from 'ethers';

// Initialize client
const clobClient = new ClobClient(
  'https://clob.polymarket.com/',
  137, // Polygon chain ID
  wallet
);

// Get order book
const orderBook = await clobClient.getOrderBook(tokenId);

// Create and submit order
const order = await clobClient.createMarketOrder({
  side: Side.BUY,
  tokenID: tokenId,
  amount: usdAmount,
  price: parseFloat(orderBook.asks[0].price),
});

await clobClient.postOrder(order, OrderType.FOK);
```

### Smart Contract Addresses (Polygon)

```typescript
const USDC = '0x2791Bca1f2de4661ED88A30C99A7a9449Aa84174';
const CTF_EXCHANGE = '0x4bFb41d5B3570DeFd03C39a9A4D8dE6Bd8B8982E';
const CTF_CORE = '0x4D97DCd97eC945f40cF65F87097ACe5EA0476045';
```

## Resources

### Official
- [Polymarket Official Docs](https://docs.polymarket.com/)
- [CLOB Client GitHub](https://github.com/Polymarket/clob-client)
- [CTF Exchange Contracts](https://github.com/Polymarket/ctf-exchange)

### Community
- [Building Arbitrage Bot](https://navnoorbawa.substack.com/p/building-a-prediction-market-arbitrage)
- [Bitquery Polymarket API](https://docs.bitquery.io/docs/examples/polymarket-api/)

## License

This documentation is provided for educational purposes.

## Language / 语言

[English](README.md) | [中文](docs/zh-CN/POLYMARKET_ARCHITECTURE.md)

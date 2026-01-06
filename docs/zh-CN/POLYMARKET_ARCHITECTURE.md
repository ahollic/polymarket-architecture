# Polymarket 技术架构详解

## 目录

1. [系统概述](#1-系统概述)
2. [核心概念](#2-核心概念)
3. [代币操作](#3-代币操作)
4. [市场结算](#4-市场结算)
5. [技术架构](#5-技术架构)
6. [交易流程](#6-交易流程)
7. [API 接口](#7-api-接口)
8. [智能合约](#8-智能合约)
9. [开发指南](#9-开发指南)
10. [进阶话题](#10-进阶话题)
11. [参考资料](#11-参考资料)

---

## 1. 系统概述

Polymarket 是全球最大的去中心化预测市场平台，基于 **Polygon 网络**构建，采用**混合去中心化架构**。

### 1.1 架构总览

```
┌─────────────────────────────────────────────────────────────┐
│                    Polymarket 生态系统                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    │
│  │   前端界面   │    │  CLOB 系统  │    │  数据 API   │    │
│  │  (Web/App)  │◄──►│  (订单撮合)  │◄──►│ (市场数据)  │    │
│  └─────────────┘    └──────┬──────┘    └─────────────┘    │
│                            │                               │
│                            ▼                               │
│                     ┌─────────────┐                       │
│                     │  智能合约层  │                       │
│                     │  (Polygon)  │                       │
│                     └──────┬──────┘                       │
│                            │                               │
│                            ▼                               │
│                     ┌─────────────┐                       │
│                     │  CTF 协议   │                       │
│                     │ (ERC-1155)  │                       │
│                     └─────────────┘                       │
└─────────────────────────────────────────────────────────────┘
```

### 1.2 核心组件

| 组件 | 功能 | 技术栈 |
|------|------|--------|
| **CLOB** | 中央限价订单簿，处理订单撮合 | Off-chain matching |
| **CTF** | 条件代币框架，管理预测市场代币 | ERC-1155 |
| **Data API** | 提供市场数据和交易历史 | REST API |
| **智能合约** | 资金托管和最终结算 | Polygon (PoS) |

---

## 2. 核心概念

### 2.1 条件代币框架 (CTF)

Polymarket 使用 **Gnosis CTF 协议**，将预测市场的结果代币化。

#### ERC-1155 多代币标准

```typescript
// ERC-1155 允许在一个合约中管理多种代币
interface IERC1155 {
    function safeBatchTransferFrom(
        address from,
        address to,
        uint256[] calldata ids,
        uint256[] calldata values,
        bytes calldata data
    ) external;
}
```

### 2.2 YES/NO 代币

每个二元预测市场都有两个结果代币：

```
市场示例: "特朗普会在 2024 年当选美国总统吗?"

┌─────────────────────────────────────┐
│     条件代币 (Condition ID)          │
│   0x1234...abcd (唯一标识符)          │
├─────────────────────────────────────┤
│                                     │
│  ┌──────────┐      ┌──────────┐    │
│  │ YES 代币  │      │ NO 代币   │    │
│  │ Token ID:│      │ Token ID:│    │
│  │ 1234...1 │      │ 1234...0 │    │
│  └──────────┘      └──────────┘    │
│                                     │
│  价格范围: $0.00 - $1.00            │
│  YES + NO = $1.00 (恒定)            │
└─────────────────────────────────────┘
```

### 2.3 Condition ID

Condition ID 是预测市场的唯一标识符：

```typescript
import { ethers } from 'ethers';

function calculateConditionId(
    oracleAddress: string,
    questionHash: string,
    outcomeSlotCount: number  // 二元市场=2, 多选市场=3+
): string {
    const encoded = ethers.utils.defaultAbiCoder.encode(
        ['address', 'bytes32', 'uint256'],
        [oracleAddress, questionHash, outcomeSlotCount]
    );
    return ethers.utils.keccak256(encoded);
}
```

### 2.4 资金流向

```
USDC (抵押品) → CTF 主代币 → 条件代币 (YES/NO) → 交易/赎回
```

---

## 3. 代币操作

### 3.1 两种开仓方式

```
┌─────────────────────────────────────────────────────────────┐
│              方式1: 直接购买 (普通交易者) ⭐推荐              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  USDC ──► CLOB 订单簿 ──► YES 或 NO                        │
│                                                             │
│  适用于: 普通用户、大多数交易者                              │
│  特点: 直接在订单簿买卖，代币来自其他用户                    │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│              方式2: Split 开仓 (做市商/LP)                   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  USDC ──► split() ──► YES + NO (1:1 铸造)                  │
│                                                             │
│  适用于: 做市商、流动性提供者、套利者                        │
│  特点: 需要与 CTF 合约交互，自己铸造代币对                   │
└─────────────────────────────────────────────────────────────┘
```

> **注意**: 大多数用户使用方式1直接交易，不需要自己 split。

### 3.2 Split 操作

将 USDC 拆分为 YES + NO 代币对：

```typescript
async function splitPosition(conditionId: string, amount: bigint) {
    const ctf = new ethers.Contract(CTF_CORE, CTF_ABI, wallet);

    // 先授权 USDC
    await usdc.approve(CTF_CORE, amount);

    // 拆分: 1 USDC → 1 YES + 1 NO
    const tx = await ctf.splitPosition(
        USDC_ADDRESS,
        ethers.constants.HashZero,  // parentCollectionId
        conditionId,
        [0b01, 0b10],               // partition (YES=01, NO=10)
        amount
    );
    await tx.wait();
}
```

### 3.3 Merge 操作

将 YES + NO 代币对合并回 USDC：

```typescript
async function mergePosition(conditionId: string, amount: bigint) {
    const ctf = new ethers.Contract(CTF_CORE, CTF_ABI, wallet);

    // 合并: 1 YES + 1 NO → 1 USDC
    const tx = await ctf.mergePositions(
        USDC_ADDRESS,
        ethers.constants.HashZero,
        conditionId,
        [0b01, 0b10],
        amount
    );
    await tx.wait();
}
```

### 3.4 操作时机

```
市场生命周期:

创建 ──────────────── 交易中 ──────────────── 结算
  │                      │                      │
  │  ✅ 可以 split       │  ✅ 可以 split       │  ❌ 不能 split
  │  ✅ 可以 merge       │  ✅ 可以 merge       │  ✅ 只能 redeem
```

### 3.5 套利机制

Split/Merge 是维持 YES + NO = $1.00 的核心机制：

```
┌─────────────────────────────────────────────────────────────┐
│                    价格套利原理                              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  情况1: YES($0.60) + NO($0.35) = $0.95 < $1.00             │
│  ─────────────────────────────────────────────────         │
│  套利操作:                                                  │
│    1. 买入 YES @ $0.60 + 买入 NO @ $0.35                   │
│    2. 调用 merge() 合并成 USDC                              │
│    3. 获得 $1.00，净赚 $0.05                                │
│                                                             │
│  情况2: YES($0.70) + NO($0.35) = $1.05 > $1.00             │
│  ─────────────────────────────────────────────────         │
│  套利操作:                                                  │
│    1. 调用 split() 将 $1 USDC 拆成 YES + NO                │
│    2. 卖出 YES @ $0.70 + 卖出 NO @ $0.35                   │
│    3. 获得 $1.05，净赚 $0.05                                │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

| 操作 | 使用场景 | 说明 |
|------|----------|------|
| **Split** | 做市商增加流动性 | 铸造新代币对 |
| **Split** | 套利 (YES+NO > $1) | 拆分后卖出两边 |
| **Merge** | 套利 (YES+NO < $1) | 买入两边后合并 |
| **Merge** | 提前退出持仓 | 同时持有 YES+NO 时 |

---

## 4. 市场结算

### 4.1 市场生命周期

```
┌─────────────────────────────────────────────────────────────┐
│                    市场生命周期                              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. 创建市场          2. 交易阶段          3. 结算阶段       │
│  ┌─────────┐        ┌─────────┐        ┌─────────┐        │
│  │ Oracle  │        │  CLOB   │        │ Oracle  │        │
│  │创建条件  │───────►│ 买卖YES │───────►│报告结果  │        │
│  │         │        │ /NO代币 │        │         │        │
│  └─────────┘        └─────────┘        └────┬────┘        │
│                                              │              │
│                                              ▼              │
│                                        ┌─────────┐        │
│                                        │  用户   │        │
│                                        │赎回代币  │        │
│                                        └─────────┘        │
└─────────────────────────────────────────────────────────────┘
```

### 4.2 Oracle 报告结果

Polymarket 使用 **UMA 预言机** 来确定市场结果：

```typescript
// Oracle 调用 reportPayouts 函数
function reportPayouts(
    bytes32 questionId,
    uint256[] calldata payouts  // [NO的赔付, YES的赔付]
) external;

// 示例
reportPayouts(questionId, [0, 1]);  // YES 获胜
reportPayouts(questionId, [1, 0]);  // NO 获胜
reportPayouts(questionId, [1, 1]);  // 平局/退款
```

### 4.3 代币价值变化

```
结算前:
┌──────────────────────────────────────┐
│  YES Token: $0.65 (市场价格)          │
│  NO Token:  $0.35 (市场价格)          │
│  YES + NO = $1.00                    │
└──────────────────────────────────────┘

结算后 (假设 YES 获胜):
┌──────────────────────────────────────┐
│  YES Token: $1.00 ✅ (可赎回)         │
│  NO Token:  $0.00 ❌ (归零)           │
└──────────────────────────────────────┘
```

### 4.4 结算数据存储

CTF Core 合约使用两个映射存储结算数据：

```solidity
contract ConditionalTokens {
    // conditionId => 分母（0=未结算, >0=已结算）
    mapping(bytes32 => uint256) public payoutDenominator;

    // conditionId => outcomeIndex => 分子
    // outcomeIndex: 0=NO, 1=YES
    mapping(bytes32 => uint256[]) public payoutNumerators;
}
```

**赎回金额 = 持有数量 × (分子 / 分母)**

### 4.5 结算场景示例

| 场景 | payouts 参数 | 分母 | 结果 |
|------|-------------|------|------|
| YES 获胜 | [0, 1] | 1 | NO=0%, YES=100% |
| NO 获胜 | [1, 0] | 1 | NO=100%, YES=0% |
| 50-50 平局 | [1, 1] | 2 | NO=50%, YES=50% |
| 70-30 部分结算 | [3, 7] | 10 | NO=30%, YES=70% |

### 4.6 赎回代币

```typescript
// 检查市场是否已结算
async function isMarketResolved(conditionId: string): Promise<boolean> {
    const ctf = new ethers.Contract(CTF_CORE, CTF_ABI, provider);
    const payoutDenominator = await ctf.payoutDenominator(conditionId);
    return payoutDenominator.gt(0);
}

// 赎回代币
async function redeemTokens(conditionId: string) {
    const ctf = new ethers.Contract(CTF_CORE, CTF_ABI, wallet);

    const tx = await ctf.redeemPositions(
        USDC_ADDRESS,
        ethers.constants.HashZero,
        conditionId,
        [0b01, 0b10]  // 赎回 YES 和 NO
    );
    await tx.wait();
}
```

### 4.7 UMA 争议解决

```
┌─────────────────────────────────────────────────────────────┐
│                    UMA 争议解决流程                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. Oracle 提交结果                                         │
│       │                                                     │
│       ▼                                                     │
│  2. 争议期 (通常 2-4 小时)                                   │
│       │                                                     │
│       ├─► 无人争议 ──► 结果生效                              │
│       │                                                     │
│       └─► 有人争议 ──► 质押保证金                            │
│               │                                             │
│               ▼                                             │
│          3. UMA DVM 投票                                    │
│               │                                             │
│               ├─► 原结果正确 ──► 争议者失去保证金             │
│               │                                             │
│               └─► 原结果错误 ──► 更正结果                    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 4.8 完整资金流向示例

```
┌─────────────────────────────────────────────────────────────┐
│                      完整资金流                              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  【开仓阶段 - 做市商创造流动性】                              │
│  做市商: 100 USDC ──► split ──► 100 YES + 100 NO           │
│                                                             │
│  【交易阶段 - 在 CLOB 订单簿交易】                           │
│  做市商: 挂卖单 100 NO @ $0.35                              │
│  用户B:  买入 100 NO @ $0.35 ──► 花费 35 USDC              │
│                                                             │
│  【结算阶段 - YES 获胜】                                     │
│  做市商: 100 YES ──► redeem ──► 100 USDC ✅                 │
│  用户B:  100 NO  ──► redeem ──► 0 USDC ❌                   │
│                                                             │
│  【最终盈亏】                                                │
│  做市商: 投入100, 卖NO得35, 赎回YES得100 = 净赚35 USDC      │
│  用户B:  买NO花35, 赎回NO得0 = 净亏35 USDC                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 5. 技术架构

### 5.1 三层架构

```
┌─────────────────────────────────────────────────────────────┐
│                      应用层 (Application Layer)             │
│  • Web 前端 (React)                                        │
│  • 移动端                                                   │
│  • 第三方应用                                               │
├─────────────────────────────────────────────────────────────┤
│                      服务层 (Service Layer)                 │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │
│  │  CLOB API   │  │  Data API   │  │ Gamma API   │        │
│  │  订单管理    │  │  市场数据    │  │  市场信息    │        │
│  └─────────────┘  └─────────────┘  └─────────────┘        │
├─────────────────────────────────────────────────────────────┤
│                      协议层 (Protocol Layer)                │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │
│  │ CTF Exchange│  │  CTF Core   │  │  USDC Token │        │
│  │ 订单撮合合约 │  │  条件代币    │  │  支付代币    │        │
│  └─────────────┘  └─────────────┘  └─────────────┘        │
└─────────────────────────────────────────────────────────────┘
```

### 5.2 网络拓扑

```
用户钱包 (EOA/Gnosis Safe)
        │
        ├─► Polygon RPC (Infura/Alchemy)
        │       │
        │       └─► CLOB HTTP API (https://clob.polymarket.com/)
        │               │
        │               ├─► POST /order (创建订单)
        │               ├─► DELETE /order (取消订单)
        │               ├─► GET /orderbook (查询订单簿)
        │               └─► WebSocket (实时订阅)
        │
        └─► Data API (https://data-api.polymarket.com/)
                │
                ├─► GET /markets (市场列表)
                ├─► GET /positions (用户持仓)
                └─► GET /prices (价格历史)
```

---

## 6. 交易流程

### 6.1 交易流程概览

```typescript
async function executeTrade() {
    // 1. 初始化 CLOB 客户端
    const clobClient = await createClobClient();

    // 2. 获取订单簿
    const orderBook = await clobClient.getOrderBook(tokenId);

    // 3. 找到最优价格
    const bestAsk = orderBook.asks[0];

    // 4. 创建市价单
    const signedOrder = await clobClient.createMarketOrder({
        side: Side.BUY,
        tokenID: tokenId,
        amount: usdAmount,
        price: parseFloat(bestAsk.price),
    });

    // 5. 提交订单
    const response = await clobClient.postOrder(signedOrder, OrderType.FOK);
}
```

### 6.2 详细流程图

```
┌──────────────────────────────────────────────────────────────┐
│                      1. 订单创建阶段                          │
└──────────────────────────────────────────────────────────────┘

用户发起交易
    │
    ├─ 钱包签名 (根据账户类型选择)
    │  ├─ SignatureType.EOA (0) - 直接 EOA 交易
    │  ├─ SignatureType.POLY_PROXY (1) - Magic/Email 登录
    │  └─ SignatureType.POLY_GNOSIS_SAFE (2) - 浏览器钱包
    │
    ├─ 生成 API Key
    │  ├─ createApiKey()  // 首次使用
    │  └─ deriveApiKey()  // 从私钥派生
    │
    └─ 创建签名订单
       ├─ createMarketOrder()  // 市价单
       └─ createLimitOrder()   // 限价单

┌──────────────────────────────────────────────────────────────┐
│                      2. 订单提交阶段                          │
└──────────────────────────────────────────────────────────────┘

签名订单
    │
    ├─ 选择订单类型
    │  ├─ OrderType.FOK (Fill-Or-Kill) - 立即全部成交或取消
    │  ├─ OrderType.IOC (Immediate-Or-Cancel) - 部分成交
    │  └─ OrderType.Limit - 挂单限价
    │
    └─ POST to CLOB API
       └─ Endpoint: https://clob.polymarket.com/order

┌──────────────────────────────────────────────────────────────┐
│                      3. 订单撮合阶段                          │
└──────────────────────────────────────────────────────────────┘

CLOB 服务器 (Off-chain Matching Engine)
    │
    ├─ 订单簿匹配
    │  ├─ Asks (卖单): 从低到高排序
    │  └─ Bids (买单): 从高到低排序
    │
    └─ 返回结果
       ├─ success: true  → 交易成功
       └─ success: false → 交易失败

┌──────────────────────────────────────────────────────────────┐
│                      4. 链上结算阶段                          │
└──────────────────────────────────────────────────────────────┘

撮合成功后
    │
    ├─ 调用 CTF Exchange 合约
    │
    └─ 资金流转
       ├─ 买方: USDC → CTF Token (YES/NO)
       └─ 卖方: CTF Token (YES/NO) → USDC
```

### 6.3 订单请求格式

```typescript
POST /order

{
  "order": {
    "maker": "0x...",           // 卖方地址
    "taker": "0x0000...0000",   // 0x0 表示任何人
    "token_id": "54708...",     // CTF 代币 ID
    "maker_amount": "5000000",  // 5 USDC (6 decimals)
    "taker_amount": "10000000", // 10 YES tokens
    "expiration": "1735689600", // Unix 时间戳
    "salt": "12345",            // 随机数
    "signature": "0x..."        // EIP-712 签名
  }
}
```

---

## 7. API 接口

### 7.1 CLOB API

**基础端点**

```typescript
const CLOB_HTTP_URL = 'https://clob.polymarket.com/';
const CLOB_WS_URL = 'wss://ws-subscriptions-clob.polymarket.com/ws';
```

**创建订单**

```typescript
POST /order
Headers: { Authorization: <api-key> }

Response: { "success": true, "order_hash": "0x..." }
```

**查询订单簿**

```typescript
GET /orderbook?token_id=<token_id>

Response:
{
  "token_id": "...",
  "asks": [{ "price": "0.65", "size": "1000" }],
  "bids": [{ "price": "0.63", "size": "2000" }]
}
```

**取消订单**

```typescript
DELETE /order
Body: { "order_id": "0x..." }
```

**WebSocket 订阅**

```typescript
const ws = new WebSocket(CLOB_WS_URL);

ws.send(JSON.stringify({
  type: 'subscriptions',
  channel: 'order_book_updates',
  payload: { token_ids: ['<token_id>'] }
}));
```

### 7.2 Data API

**基础端点**

```typescript
const DATA_API_URL = 'https://data-api.polymarket.com/';
```

**获取市场列表**

```typescript
GET /markets?active=true&limit=100

Response:
[{
  "condition_id": "0x...",
  "question": "Will Bitcoin reach $100k?",
  "outcome_prices": [0.65, 0.35],
  "volume": "500000",
  "active": true
}]
```

**获取用户持仓**

```typescript
GET /positions?user=<wallet_address>

Response:
[{
  "condition_id": "0x...",
  "side": "YES",
  "size": 1000,
  "avg_price": 0.65,
  "current_price": 0.70,
  "unrealized_pnl": 50
}]
```

**获取交易历史**

```typescript
GET /markets/<condition_id>/trades?limit=50

Response:
[{
  "transaction_hash": "0x...",
  "side": "BUY",
  "size": 100,
  "price": 0.65
}]
```

### 7.3 Gamma API

```typescript
const GAMMA_API_URL = 'https://gamma-api.polymarket.com/';

GET /markets   // 市场信息
GET /prices    // 价格历史
```

---

## 8. 智能合约

### 8.1 合约架构

```
┌─────────────────────────────────────────────────────────────┐
│                   CTF 智能合约生态系统                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌────────────────────────────────────────────────────┐    │
│  │      CTF Exchange (二元市场交易合约)                 │    │
│  │   • 处理 CTF 代币与 USDC 的原子交换                 │    │
│  │   • 用于 YES/NO 二选一市场                          │    │
│  └────────────────────────────────────────────────────┘    │
│                           │                                │
│  ┌────────────────────────────────────────────────────┐    │
│  │      Neg Risk CTF Exchange (多选市场交易合约)       │    │
│  │   • 处理多选项市场 (3+ 个结果)                      │    │
│  │   • 与 Neg Risk Adapter 配合使用                   │    │
│  └────────────────────────────────────────────────────┘    │
│                           │                                │
│  ┌────────────────────────────────────────────────────┐    │
│  │           CTF Core (条件代币核心)                    │    │
│  │   • 部署条件代币 (ERC-1155)                         │    │
│  │   • split/merge position                           │    │
│  └────────────────────────────────────────────────────┘    │
│                           │                                │
│  ┌────────────────────────────────────────────────────┐    │
│  │           Oracle Manager (预言机管理)               │    │
│  │   • 管理 UMA 预言机                                 │    │
│  │   • 提交和验证市场结果                              │    │
│  └────────────────────────────────────────────────────┘    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 8.2 合约地址 (Polygon)

```typescript
// USDC.e (Polygon 桥接版 USDC，Polymarket 使用)
const USDC_ADDRESS = '0x2791Bca1f2de4661ED88A30C99A7a9449Aa84174';

// CTF Exchange (二元市场)
const CTF_EXCHANGE = '0x4bFb41d5B3570DeFd03C39a9A4D8dE6Bd8B8982E';

// CTF Core (条件代币核心)
const CTF_CORE = '0x4D97DCd97eC945f40cF65F87097ACe5EA0476045';

// Neg Risk CTF Exchange (多选市场)
const NEG_RISK_CTF_EXCHANGE = '0xC5d563A36AE78145C45a50134d48A1215220f80a';

// Neg Risk Adapter (多选市场适配器)
const NEG_RISK_ADAPTER = '0xd91E80cF2E7be2e162c6513ceD06f1dD0dA35296';
```

### 8.3 合约交互示例

```typescript
import { ethers } from 'ethers';

const provider = new ethers.providers.JsonRpcProvider(RPC_URL);
const wallet = new ethers.Wallet(PRIVATE_KEY, provider);

const ctfContract = new ethers.Contract(CTF_CORE, CTF_ABI, wallet);

// 查询代币余额
async function getTokenBalance(tokenId: string): Promise<bigint> {
  return await ctfContract.balanceOf(wallet.address, tokenId);
}
```

### 8.4 Exchange 与 Core 的关系

```
┌─────────────────────────────────────────────────────────────────┐
│                     CTF Exchange (交易结算层)                    │
│  • 订单撮合结算                                                  │
│  • 只有 Operator 可以调用交易函数                                │
│  • 处理 USDC ↔ CTF Token 原子交换                               │
├─────────────────────────────────────────────────────────────────┤
│                          │ 内部调用                              │
│                          ▼                                       │
├─────────────────────────────────────────────────────────────────┤
│                     CTF Core (底层协议层)                        │
│  • ERC-1155 代币管理                                             │
│  • split() / merge() / redeemPositions()                        │
│  • 任何人都可以直接调用                                          │
└─────────────────────────────────────────────────────────────────┘
```

**简单说**：Core 是底层代币协议（无需许可），Exchange 是建立在其上的交易撮合层（需要 Operator 权限）。

### 8.5 Exchange 合约函数

#### 交易函数（仅 Operator 可调用）

| 函数 | 参数 | 功能 |
|------|------|------|
| `fillOrder` | `(Order order, uint256 fillAmount)` | 填充单个订单 |
| `fillOrders` | `(Order[] orders, uint256[] fillAmounts)` | 批量填充多个订单 |
| `matchOrders` | `(Order takerOrder, Order[] makerOrders, uint256 takerFillAmount, uint256[] makerFillAmounts)` | 撮合 taker 与 maker 订单 |

#### 管理函数（仅 Admin 可调用）

| 函数 | 参数 | 功能 |
|------|------|------|
| `registerToken` | `(uint256 token, uint256 complement, bytes32 conditionId)` | **注册新市场的代币对** |
| `pauseTrading` | `()` | 暂停交易 |
| `unpauseTrading` | `()` | 恢复交易 |
| `setProxyFactory` | `(address newProxyFactory)` | 设置代理钱包工厂 |
| `setSafeFactory` | `(address newSafeFactory)` | 设置 Safe 钱包工厂 |

### 8.6 订单撮合场景

Exchange 合约支持三种撮合模式：

```
场景1: NORMAL（普通交易）
═══════════════════════════════════════════════════════════════
UserA 买 100 YES @ $0.50  ←→  UserB 卖 50 YES @ $0.50

流程:
  1. UserB 的 50 YES 代币 → Exchange
  2. UserA 的 25 USDC → Exchange
  3. Exchange 转 50 YES → UserA
  4. Exchange 转 25 USDC → UserB

场景2: MINT（铸造撮合）
═══════════════════════════════════════════════════════════════
UserA 买 YES @ $0.50  ←→  UserB 买 NO @ $0.50

流程:
  1. UserA 的 25 USDC → Exchange
  2. UserB 的 25 USDC → Exchange
  3. Exchange 调用 CTF.split() 铸造 50 YES + 50 NO
  4. 50 YES → UserA
  5. 50 NO → UserB

场景3: MERGE（合并撮合）
═══════════════════════════════════════════════════════════════
UserA 卖 50 YES @ $0.50  ←→  UserB 卖 50 NO @ $0.50

流程:
  1. UserA 的 50 YES → Exchange
  2. UserB 的 50 NO → Exchange
  3. Exchange 调用 CTF.merge() 合并成 50 USDC
  4. 25 USDC → UserA
  5. 25 USDC → UserB
```

### 8.7 添加新市场的完整流程

```
1. CTF Core: prepareCondition(oracle, questionId, outcomeSlotCount)
   │  └─► 生成 conditionId
   │
   ▼
2. CTF Exchange: registerToken(tokenId, complementId, conditionId)
   │  └─► Admin 调用，注册 YES/NO 代币对到 Exchange
   │
   ▼
3. CLOB 后端: 关联市场元数据
   │  └─► 标题、描述、结束时间等
   │
   ▼
4. 市场上线，开始交易
```

### 8.8 直接调用 CTF Core（绕过 Exchange/CLOB）

CTF Core 是底层协议，**任何人都可以直接调用**，无需通过 Exchange 或 CLOB。

#### 交易方式对比

```
┌─────────────────────────────────────────────────────────────────┐
│                    交易方式对比                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  方式1: 标准 Polymarket 流程                                     │
│  ════════════════════════════                                   │
│  用户 → CLOB API → Operator → Exchange → CTF Core               │
│  ✅ 有流动性  ✅ 价格发现  ❌ 需要 API Key                        │
│                                                                  │
│  方式2: 直接调用 CTF Core                                        │
│  ════════════════════════════                                   │
│  用户 → CTF Core (split/merge)                                  │
│  ✅ 无需许可  ❌ 只能铸造/合并  ❌ 无法与他人交易                  │
│                                                                  │
│  方式3: P2P 转账 + 链下协商                                      │
│  ════════════════════════════                                   │
│  用户A ──(CTF.safeTransferFrom)──► 用户B                        │
│  用户B ──(USDC.transfer)──► 用户A                               │
│  ✅ 无需许可  ❌ 非原子性  ❌ 需信任对方                          │
│                                                                  │
│  方式4: 自建 Swap 合约                                           │
│  ════════════════════════════                                   │
│  用户 → 你的合约 → CTF Core                                      │
│  ✅ 原子交换  ✅ 无需许可  ✅ 可自定义逻辑                        │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

#### CTF Core 可直接调用的函数

```solidity
// 1. 铸造代币对: 1 USDC → 1 YES + 1 NO
function splitPosition(
    IERC20 collateralToken,      // USDC 地址
    bytes32 parentCollectionId,  // 通常为 0x0
    bytes32 conditionId,         // 市场条件ID
    uint256[] partition,         // [0b01, 0b10] = YES, NO
    uint256 amount               // USDC 数量
) external;

// 2. 合并代币对: 1 YES + 1 NO → 1 USDC
function mergePositions(
    IERC20 collateralToken,
    bytes32 parentCollectionId,
    bytes32 conditionId,
    uint256[] partition,
    uint256 amount
) external;

// 3. 结算后赎回
function redeemPositions(
    IERC20 collateralToken,
    bytes32 parentCollectionId,
    bytes32 conditionId,
    uint256[] indexSets
) external;

// 4. ERC-1155 标准转账
function safeTransferFrom(
    address from,
    address to,
    uint256 id,        // tokenId
    uint256 amount,
    bytes data
) external;
```

#### 自建原子 Swap 合约示例

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

import "@openzeppelin/contracts/token/ERC20/IERC20.sol";
import "@openzeppelin/contracts/token/ERC1155/IERC1155.sol";

/// @title SimpleCtfSwap
/// @notice 简单的 CTF 代币原子交换合约
contract SimpleCtfSwap {
    IERC20 public immutable usdc;
    IERC1155 public immutable ctf;

    constructor(address _usdc, address _ctf) {
        usdc = IERC20(_usdc);
        ctf = IERC1155(_ctf);
    }

    /// @notice 原子交换: USDC ↔ CTF Token
    /// @dev 双方需要先 approve 本合约
    /// @param buyer 买 CTF 的人（支付 USDC）
    /// @param seller 卖 CTF 的人（支付 CTF Token）
    /// @param tokenId YES 或 NO 的 tokenId
    /// @param tokenAmount CTF 代币数量
    /// @param usdcAmount USDC 数量（6 decimals）
    function swap(
        address buyer,
        address seller,
        uint256 tokenId,
        uint256 tokenAmount,
        uint256 usdcAmount
    ) external {
        // 原子性：要么全部成功，要么全部回滚
        usdc.transferFrom(buyer, seller, usdcAmount);
        ctf.safeTransferFrom(seller, buyer, tokenId, tokenAmount, "");
    }
}
```

#### 高级应用场景

| 场景 | 实现方式 | 优势 |
|------|----------|------|
| **套利机器人** | 直接调用 CTF Core 的 split/merge | 监测 YES+NO 价格偏离 $1.00 时套利 |
| **OTC 大宗交易** | 自建合约原子结算 | 避免在 CLOB 产生滑点 |
| **跨平台套利** | ERC-1155 在任意 DEX 交易 | CTF 代币可在 OpenSea 等平台交易 |
| **自建做市系统** | 不依赖 Polymarket CLOB | 直接在链上提供流动性 |

#### 限制说明

| 绕过方式 | 可行性 | 说明 |
|---------|--------|------|
| 绕过 CLOB API | ✅ 可以 | 失去订单簿流动性和价格发现 |
| 绕过 Exchange | ✅ 可以 | 需要自己实现原子交换逻辑 |
| 绕过 CTF Core | ❌ 不可以 | 代币本身存储在 CTF Core，无法绕过 |

---

## 9. 开发指南

### 9.1 项目初始化

```bash
npm install @polymarket/clob-client ethers
cp .env.example .env
```

### 9.2 创建 CLOB 客户端

```typescript
import { ClobClient } from '@polymarket/clob-client';
import { SignatureType } from '@polymarket/order-utils';

async function createClient() {
  const chainId = 137;  // Polygon
  const host = 'https://clob.polymarket.com/';
  const wallet = new ethers.Wallet(PRIVATE_KEY);

  // 检测钱包类型
  const isGnosisSafe = await checkIfGnosisSafe(wallet.address);
  const signatureType = isGnosisSafe
    ? SignatureType.POLY_GNOSIS_SAFE
    : SignatureType.EOA;

  // 创建客户端
  const clobClient = new ClobClient(
    host, chainId, wallet, undefined,
    signatureType,
    isGnosisSafe ? wallet.address : undefined
  );

  // 设置 API 密钥
  const creds = await clobClient.createApiKey();

  // 重新创建客户端（带凭证）
  return new ClobClient(
    host, chainId, wallet, creds,
    signatureType,
    isGnosisSafe ? wallet.address : undefined
  );
}
```

### 9.3 执行交易

```typescript
import { Side, OrderType } from '@polymarket/clob-client';

async function placeBuyOrder(clobClient, tokenId, usdAmount) {
  const orderBook = await clobClient.getOrderBook(tokenId);
  const bestAsk = orderBook.asks[0];

  const signedOrder = await clobClient.createMarketOrder({
    side: Side.BUY,
    tokenID: tokenId,
    amount: usdAmount,
    price: parseFloat(bestAsk.price),
  });

  return await clobClient.postOrder(signedOrder, OrderType.FOK);
}
```

### 9.4 错误处理

```typescript
const errorTypes = {
  INSUFFICIENT_BALANCE: 'not enough balance',
  INSUFFICIENT_ALLOWANCE: 'allowance',
  PRICE_SLIPPAGE: 'price',
  INVALID_ORDER_SIZE: 'minimum',
  ORDER_BOOK_EMPTY: 'no bids',
};

function extractOrderError(response) {
  if (!response || typeof response !== 'object') return undefined;

  if (typeof response.error === 'string') return response.error;
  if (typeof response.message === 'string') return response.message;

  return undefined;
}
```

---

## 10. 进阶话题

### 10.1 Gnosis Safe 集成

Polymarket 使用三种签名类型：

| SignatureType | 值 | 适用场景 |
|---------------|-----|---------|
| `EOA` | 0 | 直接 EOA 交易 |
| `POLY_PROXY` | 1 | Magic/Email 登录 |
| `POLY_GNOSIS_SAFE` | 2 | 浏览器钱包 |

#### 代理钱包架构

当用户使用 MetaMask 登录 Polymarket 时，系统会创建一个 **Gnosis Safe 代理钱包**：

```
┌─────────────────────────────────────────────────────────────┐
│                    Polymarket 钱包架构                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  你的 MetaMask 钱包 (EOA)                                   │
│  地址: 0xABC...123                                         │
│       │                                                     │
│       │ 控制 (Owner)                                        │
│       ▼                                                     │
│  Polymarket 代理钱包 (Gnosis Safe)                          │
│  地址: 0xDEF...456  ← 这是你在 Polymarket 上显示的地址       │
│       │                                                     │
│       └─► 所有交易、持仓、充值都通过这个地址                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**代理钱包完全属于你** - 使用 1-of-1 单签配置，Polymarket 没有任何控制权。

#### 为什么使用 Gnosis Safe？

| 特性 | EOA | Gnosis Safe |
|------|-----|-------------|
| Gas 优化 | ❌ | ✅ 批量交易省 Gas |
| 交易聚合 | ❌ | ✅ 多个操作一次执行 |
| 可升级性 | ❌ | ✅ 支持模块扩展 |


## 11. 参考资料

### 官方文档
- [Polymarket 官方文档](https://docs.polymarket.com/)
- [CLOB 介绍](https://docs.polymarket.com/developers/CLOB/introduction)
- [CTF 协议概述](https://docs.polymarket.com/developers/CTF/overview)

### 技术分析
- [How Polymarket Works](https://rocknblock.io/blog/how-polymarket-works-the-tech-behind-prediction-markets)
- [Building a Prediction Market Arbitrage Bot](https://navnoorbawa.substack.com/p/building-a-prediction-market-arbitrage)

### 开源项目
- [@polymarket/clob-client](https://github.com/Polymarket/clob-client) - 官方 CLOB 客户端
- [Polymarket/ctf-exchange](https://github.com/Polymarket/ctf-exchange) - CTF 交换合约
- [Polymarket Agents](https://github.com/Polymarket/agents) - AI 交易代理框架

### 社区资源
- [Bitquery Polymarket Data API](https://docs.bitquery.io/docs/examples/polymarket-api/)
- [ChainSecurity 审计报告](https://old.chainsecurity.com/wp-content/uploads/2024/04/ChainSecurity_Polymarket_Conditional_Tokens_audit.pdf)

---

**语言 / Language:** [English](../en/) | [中文](./)

# MEV 入门指南

> 作者: Krito ⚔️ | 整理于 2026-02

## 什么是 MEV？

**MEV (Maximal Extractable Value)** 是指矿工/验证者通过重新排序、插入或审查区块内的交易来获取的额外价值。

简单说：**谁控制交易顺序，谁就能赚钱**。

---

## MEV 的类型

### 1. 套利 (Arbitrage)
同一资产在不同 DEX 价格不同 → 低买高卖

```
Uniswap: 1 ETH = 3000 USDC
SushiSwap: 1 ETH = 3010 USDC

→ 在 Uniswap 买 ETH，在 SushiSwap 卖
→ 赚 10 USDC (扣除 Gas)
```

**难度**: ⭐⭐ (入门级，但竞争激烈)

### 2. 三明治攻击 (Sandwich Attack)
看到用户的大额交易 → 在他前面买入，后面卖出

```
用户: 买 100 ETH
攻击者: 
  1. 先买 ETH (拉高价格)
  2. 用户以更高价买入
  3. 卖出 ETH (赚取差价)
```

**难度**: ⭐⭐⭐ (需要快速节点)
**道德**: 有争议，被认为是"掠夺性"行为

### 3. 清算 (Liquidation)
借贷协议用户抵押不足 → 帮协议还债，获得奖励

```
用户在 Aave 借款:
- 抵押: 1 ETH ($3000)
- 借款: 2000 USDC
- 清算线: 健康因子 < 1

ETH 跌到 $2200:
→ 健康因子 < 1
→ 可以清算
→ 还 1000 USDC，获得价值 1050 USDC 的 ETH
```

**难度**: ⭐⭐ (竞争相对小)
**推荐**: 适合入门

### 4. NFT 狙击
新 NFT 发售 → 抢购稀有款 → 高价卖出

**难度**: ⭐⭐⭐⭐ (需要分析稀有度)

---

## 技术栈

### 必备
- **节点**: Alchemy, Infura, QuickNode (付费更快)
- **语言**: Solidity, JavaScript/TypeScript, Rust
- **框架**: ethers.js, web3.py, Foundry

### 进阶
- **Flashbots**: 私有交易池，防止被抢跑
- **MEV-Boost**: Proposer-Builder Separation
- **私有节点**: 自建 Geth/Erigon 更快

---

## 闪电贷 (Flash Loan)

无抵押借贷，但必须在同一交易内还款。

**用途**:
- 套利（不需要本金）
- 清算（不需要本金）
- 抵押品交换

**平台**:
- Aave: 0.09% 手续费
- dYdX: 免费
- Uniswap V3: 0.3% 手续费

```solidity
// 简化示例
function flashLoanArbitrage() external {
    // 1. 从 Aave 借 1000 USDC
    aave.flashLoan(1000 USDC);
    
    // 2. 在 DEX A 买 ETH
    dexA.swap(USDC -> ETH);
    
    // 3. 在 DEX B 卖 ETH
    dexB.swap(ETH -> USDC);
    
    // 4. 还款 + 手续费
    aave.repay(1000.9 USDC);
    
    // 5. 剩余的就是利润
}
```

---

## Flashbots

### 为什么需要？
公开 mempool 里的交易会被抢跑。Flashbots 提供私有通道。

### 工作原理
1. 你提交交易到 Flashbots 而不是公开 mempool
2. Flashbots 打包给矿工/验证者
3. 矿工根据你的出价决定是否包含

### 使用方法
```javascript
import { FlashbotsBundleProvider } from "@flashbots/ethers-provider-bundle";

const flashbotsProvider = await FlashbotsBundleProvider.create(
  provider,
  authSigner,
  "https://relay.flashbots.net"
);

const bundle = [
  { signedTransaction: tx1 },
  { signedTransaction: tx2 }
];

await flashbotsProvider.sendBundle(bundle, targetBlock);
```

---

## 实战建议

### 入门路线
1. **先学 Solidity** - 至少能读懂合约
2. **跑模拟** - 用 Foundry fork mainnet 测试
3. **从清算开始** - 竞争相对小
4. **小资金试错** - 别一上来就梭哈

### 成本预估
- 节点: $50-500/月
- Gas: 变动大
- 学习时间: 1-3 个月

### 常见坑
- Gas 估算错误 → 交易失败但花了钱
- 被抢跑 → 用 Flashbots
- 滑点过大 → 设置最小收益
- 合约漏洞 → 用成熟框架，审计

---

## 资源

### 必读
- [Flashbots Docs](https://docs.flashbots.net/)
- [MEV Wiki](https://www.mev.wiki/)
- [Paradigm MEV Research](https://www.paradigm.xyz/2021/02/mev-and-me)

### 工具
- [EigenPhi](https://eigenphi.io/) - MEV 数据分析
- [Flashbots Explorer](https://explore.flashbots.net/)
- [MEV Blocker](https://mevblocker.io/) - 保护你的交易

### 社区
- Flashbots Discord
- MEV Research Twitter

---

## 风险提示

⚠️ **MEV 不是稳赚的**

- 竞争极其激烈
- 需要持续优化
- Gas 费用高
- 可能亏损

**建议**: 先用模拟环境练习，小资金试错，不要 all-in。

---

*Last updated: 2026-02-01*

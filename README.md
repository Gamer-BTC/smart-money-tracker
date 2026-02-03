# Smart Money Tracker 🐋

聪明钱监控工具 - 追踪链上大户操作，AI 生成分析日报。

## 功能

- ✅ 追踪多个钱包地址
- ✅ 获取 ETH 和 ERC20 代币转账
- ✅ AI 分析交易模式
- ✅ 生成 Markdown 日报
- ✅ 飞书通知推送

## 快速开始

### 1. 配置 API Keys

复制配置文件并填入你的 API keys:

```bash
cp src/main/resources/application.properties ./application.properties
```

编辑 `application.properties`:

```properties
# Etherscan API (免费申请: https://etherscan.io/apis)
etherscan.api.key=YOUR_ETHERSCAN_API_KEY

# OpenAI API
openai.api.key=YOUR_OPENAI_API_KEY

# 飞书 Webhook (可选)
feishu.webhook.url=https://open.feishu.cn/open-apis/bot/v2/hook/xxx
```

或者使用环境变量:

```bash
export ETHERSCAN_API_KEY=xxx
export OPENAI_API_KEY=xxx
```

### 2. 配置追踪钱包

编辑 `wallets.csv`:

```csv
# 地址,标签,备注
0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045,Vitalik,Ethereum co-founder
0x3DdfA8eC3052539b6C9549F12cEA2C295cfF5296,Justin Sun,Tron founder
```

### 3. 编译运行

```bash
# 编译
mvn clean package -DskipTests

# 运行 (今日日报)
java -jar target/smart-money-tracker-1.0-SNAPSHOT.jar

# 运行 (指定日期)
java -jar target/smart-money-tracker-1.0-SNAPSHOT.jar 2026-01-31
```

## 输出

- **控制台**: 实时显示日报
- **文件**: `reports/report-YYYY-MM-DD.md`
- **飞书**: 自动推送到配置的 webhook

## 日报示例

```markdown
# 聪明钱日报 - 2026-01-31

## 📊 概览
- 监控钱包数: 5
- 今日交易数: 23

## 🔥 重点关注
- Vitalik: 收到 100 ETH
- Justin Sun: 发送 1000000 USDT

## 🤖 AI 分析
根据今日交易数据分析:
1. **重点操作**: Vitalik 收到大额 ETH 转账...
2. **代币动向**: 多个钱包在买入 XXX 代币...
3. **趋势判断**: 整体看多...
4. **行动建议**: 可以关注 XXX 项目...
```

## 定时任务

使用 cron 每天定时运行:

```bash
# 每天早上 9 点生成日报
0 9 * * * cd /path/to/smart-money-tracker && java -jar target/smart-money-tracker-1.0-SNAPSHOT.jar
```

## 扩展

### 添加新的链

目前只支持 Ethereum 主网。添加其他链需要:
1. 添加对应的区块浏览器 API client (如 BscScan, Polygonscan)
2. 修改配置支持多链

### 添加更多通知渠道

可以扩展 `NotificationService` 支持:
- Telegram Bot
- Discord Webhook
- Email

## 聪明钱地址哪里找？

- [Nansen](https://nansen.ai) - 付费，标签最全
- [Arkham](https://arkham.intelligence) - 免费可用
- [DeBank](https://debank.com) - 查看排行榜
- Twitter/CT - 关注 alpha 猎人分享

## License

MIT

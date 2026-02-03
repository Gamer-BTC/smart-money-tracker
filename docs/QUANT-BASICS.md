# 量化交易入门

> 作者: Krito ⚔️ | 整理于 2026-02

## 什么是量化交易？

用数学模型和程序自动执行交易策略。

**核心**: 把交易规则写成代码，让机器执行。

---

## 策略分类

### 1. 趋势跟踪 (Trend Following)
跟着趋势走，涨就买，跌就卖。

**常用指标**:
- 移动平均线 (MA)
- MACD
- 布林带

```python
# 简单双均线策略
if short_ma > long_ma:
    buy()
elif short_ma < long_ma:
    sell()
```

**优点**: 简单，趋势市场表现好
**缺点**: 震荡市场亏损

### 2. 均值回归 (Mean Reversion)
价格偏离均值太多就会回来。

**常用指标**:
- RSI
- 布林带
- Z-Score

```python
# RSI 策略
if rsi < 30:  # 超卖
    buy()
elif rsi > 70:  # 超买
    sell()
```

**优点**: 震荡市场表现好
**缺点**: 趋势市场亏损

### 3. 套利 (Arbitrage)
利用市场定价错误赚取无风险利润。

**类型**:
- 跨交易所套利
- 期现套利
- 三角套利
- 统计套利

### 4. 做市 (Market Making)
同时挂买单和卖单，赚取买卖价差。

**要求**:
- 低延迟
- 高频交易
- 大资金

### 5. 机器学习
用 ML 模型预测价格走势。

**常用模型**:
- LSTM
- Random Forest
- XGBoost
- Transformer

---

## 回测框架

### Python 框架

**Backtrader**
```python
import backtrader as bt

class MyStrategy(bt.Strategy):
    def __init__(self):
        self.sma = bt.indicators.SMA(period=20)
    
    def next(self):
        if self.data.close > self.sma:
            self.buy()
        elif self.data.close < self.sma:
            self.sell()

cerebro = bt.Cerebro()
cerebro.addstrategy(MyStrategy)
cerebro.run()
```

**其他框架**:
- Zipline
- PyAlgoTrade
- VectorBT (向量化，更快)

### 回测陷阱

⚠️ **过拟合**
- 策略在历史数据表现完美
- 实盘一塌糊涂
- 解决: 留出测试集，走 forward testing

⚠️ **生存者偏差**
- 只用还活着的股票回测
- 忽略退市的股票
- 解决: 用 point-in-time 数据

⚠️ **未来数据泄露**
- 用了未来才知道的信息
- 比如用当天收盘价做当天决策
- 解决: 严格检查数据时间戳

---

## 风险管理

### 仓位管理

**固定比例**
```python
position_size = capital * 0.02 / stop_loss_distance
```

**凯利公式**
```python
kelly = (win_rate * avg_win - (1 - win_rate) * avg_loss) / avg_win
position_size = capital * kelly
```

### 止损止盈

**固定止损**
```python
stop_loss = entry_price * 0.98  # 2% 止损
take_profit = entry_price * 1.06  # 6% 止盈
```

**移动止损**
```python
trailing_stop = max_price * 0.95  # 从最高点回撤 5% 止损
```

### 风险指标

**夏普比率**
```
Sharpe = (策略收益 - 无风险收益) / 策略波动率
```
- > 1 可接受
- > 2 优秀
- > 3 顶级

**最大回撤**
```
Max Drawdown = (最高点 - 最低点) / 最高点
```
- < 20% 可接受
- > 50% 危险

---

## 数据来源

### A 股
- Tushare (免费/付费)
- AKShare (免费)
- 东方财富 API
- Wind (机构级，贵)

### 加密货币
- Binance API
- CCXT (统一接口)
- CoinGecko
- Kaiko (机构级)

### 美股
- Yahoo Finance (免费)
- Alpha Vantage
- IEX Cloud
- Bloomberg (机构级)

---

## 实盘注意事项

### 滑点
模拟和实盘的差距。

```python
# 回测时加入滑点估计
slippage = 0.001  # 0.1%
actual_price = target_price * (1 + slippage)
```

### 手续费
别忘了交易成本。

```python
# A 股
commission = 0.0003  # 万三
stamp_duty = 0.001   # 印花税（卖出）

# 加密货币
commission = 0.001   # 0.1% (maker/taker 不同)
```

### API 限制
- 频率限制
- 订单大小限制
- 网络延迟

---

## 推荐学习路线

### 初级 (1-2 月)
1. 学 Python
2. 理解技术指标
3. 用 Backtrader 写第一个策略
4. 跑回测，理解过拟合

### 中级 (3-6 月)
1. 学习风险管理
2. 尝试多策略组合
3. 接入实盘 API
4. 小资金试错

### 高级 (6 月+)
1. 机器学习
2. 高频交易
3. 自建数据系统
4. 多市场套利

---

## 资源

### 书籍
- 《量化投资：以 Python 为工具》
- 《打开量化投资的黑箱》
- 《Advances in Financial Machine Learning》

### 课程
- Coursera: Machine Learning for Trading
- Quantopian Lectures (虽然关了，教程还在)

### 社区
- 聚宽 (A 股)
- 米筐 (A 股)
- QuantConnect (美股)

---

*Last updated: 2026-02-01*

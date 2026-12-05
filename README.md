# chanquant — 缠论量化策略系统

基于 [czsc](https://github.com/waditu/czsc)（waditu/czsc，作者 zengbin93）开发的缠论量化策略研究与回测项目。

> czsc 1.0 起核心计算（分型、笔、中枢、信号、回测）由 Rust 实现，本项目在其 Python 接口之上组织数据、策略与回测流程。

## 环境

```bash
conda activate chanquant          # Python 3.11
pip install -r requirements.txt   # czsc>=1.0.2, baostock 等
```

## 快速开始

```bash
# 本地行情库回测（默认前复权日线）
python scripts/run_backtest.py --symbol sh.600519
# 30 分钟级别（由 1 分钟线现场合成）
python scripts/run_backtest.py --symbol sz.000001 --freq 30分钟 --data-sdt 20250101 --sdt 20250601
# 离线模拟数据 / 在线 baostock
python scripts/run_backtest.py --mock
python scripts/run_backtest.py --symbol sh.600519 --source baostock
# 测试
python -m pytest tests
```

```python
from chanquant.data import load_local_bars
load_local_bars("sh.600519", freq="日线", sdt="2021-01-01", adjust="qfq")   # qfq / hfq / none
load_local_bars("sz.000001", freq="5分钟", sdt="2026-01-01", edt="2026-03-01")
```

## 本地行情库（data/，不入 git）

| 路径 | 内容 | 来源 |
|---|---|---|
| `kline/day/YYYY.parquet` | 日线，不复权，2020-01 ~ 2026-12-03，含退市股，按 (code, dt) 排序；`source` 列标明来源 | ≤2026-06-15：baostock（NAS 导出 + 退市股补充）；之后：1 分钟线合成 |
| `kline/1min/YYYY/YYYYMM.parquet` | 1 分钟线，不复权，2020-01 ~ 2026-12-03，按 (code, dt) 排序 | 用户提供（tushare 格式） |
| `adj_factor.parquet` | 复权因子（除权除息事件表），`source` 列标明 baostock / sina | baostock，冲突处用新浪 |
| `stocks.parquet` / `stock_basic.parquet` | 股票列表 / 证券资料（含退市） | |
| `raw_sql/`、`raw_1min/` | 原始数据备份 | |
| `qc/` | 数据核对报告 | |

- 代码统一为 baostock 格式 `sh.600000`，**不含北交所**。
- **分钟线只存 1 分钟**，5/15/30/60 分钟由 `chanquant/data/resample.py` 现场合成（结束时间标记；60 分钟为 10:30/11:30/14:00/15:00；09:30 集合竞价并入第一根；停牌日丢弃）。
- 复权：后复权 = 原始价 × back_factor；前复权 = 原始价 × back_factor / 最新 back_factor。

数据脚本（`scripts/data/`）：`convert_sql.py`（日线 SQL→Parquet）、`convert_1min.py`（1 分钟→Parquet）、
`download_adj_factor.py` / `fix_adj_factor.py`（复权因子下载与基于交易所昨收的校正）、
`build_day_from_1min.py`（用 1 分钟线补日线缺口）、`refresh_day_baostock.py`（用 baostock 覆盖指定股票日线）、
`update_kline.py` / `update_day_web.py`（日线增量，baostock / 新浪腾讯）、
`check_quality.py` / `check_1min.py` / `verify_sources.py`（内部检查与多源交叉核对）。

### 已知数据问题

- 1 分钟线 2020-01 ~ 2021-03 由快照合成，约 20~30% 的交易日 1 分钟最高/最低未触及当日真实最高/最低（偏差中位数约 0.1%）；2021-04 起正常。
- `source=1min` 的日线（2026-06-16 起）：换手率为空；无开盘集合竞价成交的日子开盘价可能略有偏差（约 0.5% 的行）；简称为当前简称。
- 改代码股票：sz.300114 → sz.302132（中航成飞），日线全部历史在新代码下，1 分钟线 2025-02 前在旧代码下。
- 日线 `limit_status` 跌停标记严重缺失、2026-06-16 后为空，勿用。
- 复权因子与交易所昨收有 12 处冲突（9 只股票，缩股/重整类），见 `data/qc/adj_conflicts_final.csv`。

## 缠论多级别区间套策略（全市场组合）

`chanquant/strategies/chan_mtf.py`（信号）+ `chanquant/portfolio.py`（交易与组合）+ `scripts/run_chan_portfolio.py`（运行）。

- 级别配对（大级别买点 + 次级别一买/二买确认）：日线→30分钟、60分钟→15分钟、30分钟→5分钟；以 5 分钟为基础周期
- 买点：一买 `cxt_first_buy_V221126`、二买 `cxt_second_bs_V240524`、三买 `cxt_third_bs_V230318`、类二买 = 二买与三买同时成立
- 交易：信号 K 线收盘确认、下一根 5 分钟开盘成交；涨停开盘不买、T+1、跌停封死顺延卖出；移动止盈（默认回撤 8%）
- 组合：最多 N 只（默认 10）等权；排除 ST/退市整理/上市不足 60 日/20 日均额 < 5000 万；费用含佣金、印花税、滑点
- 信号按股票缓存在 `data/cache/`，改交易参数重跑很快

```bash
python scripts/run_chan_portfolio.py --n 200                 # 随机 200 只
python scripts/run_chan_portfolio.py --all --workers 10      # 全市场（首次约 3 小时）
python scripts/run_chan_portfolio.py --n 200 --trail 0.1 --max-pos 5
```

## 本地网页界面

```bash
python scripts/run_web.py            # 打开 http://127.0.0.1:8765（只监听本机）
```

`chanquant/web/`（只用 Python 标准库，无需额外安装）：

- **今天**：最近回测、后台任务、数据提醒；输入代码直接看图
- **新建回测**：chan30 / chan_mtf / 单股，表单即命令行参数，后台运行、实时看日志和进度
- **回测结果**：绩效、净值与回撤、按买点 / 卖出原因统计、成交明细（点一行看该笔交易的 30F 图）
- **个股图表**：任选股票、周期（1d / 60 / 30 / 15 / 5 / 1min）、时间段；笔、中枢、分型、包含处理、MACD、背驰、买卖点可开关
- **逐步回放**：把 K 线 → 包含处理 → 分型 → 笔 → 中枢 → MACD → 背驰 → 买点 → 卖点 逐步画出，可暂停、单步、拖动、调速；
  「按时间一根根走」只用当时已有的数据，也会演示 czsc 撤销并延伸已完成笔
- **数据**：行情库覆盖、更新 / 修复 / 检查脚本一键运行、复权冲突与 qc 报告

结构与买卖点口径同 `docs/缠论30F类二买三买策略说明.pdf`：买卖点只在 30 分钟识别（一买用版本 B），日线显示日线过滤，5 分钟显示 5F 进场触发，其他周期只画结构。后台任务日志在 `results/web_jobs/`。

### 发给别人用

```bash
python scripts/pack_share.py                     # 输出到 share/：代码、基础数据、每年一个数据包、回测结果
python scripts/pack_share.py --years 2025 2026   # 数据只打这几年
```

对方（Windows）解压代码包，把数据包放进同一文件夹双击 `unpack_data.bat`，装 Python 3.11 后双击 `setup_windows.bat`，
以后双击 `start_web.bat` 打开网页；详见 `docs/给朋友的使用说明.md`（代码包里的 `使用说明.md`）。

## 编写新策略

1. 继承 `czsc.CzscStrategyBase`，实现 `positions` 属性，返回 `Position` 列表；
2. 每个 `Position` 由开仓 `Event`（LO/SO）与平仓 `Event`（LE/SE）组成，`Event` 由信号字符串组合；
3. 信号字符串格式：`周期_参数_名称_v1_v2_v3_score`，如 `日线_D1B_BUY1V221126_一买_任意_任意_0`；
4. 在 `chanquant/strategies/__init__.py` 的 `STRATEGIES` 中注册。

查看可用信号：

```python
import czsc._native as n
n.list_signal_names()                          # 200+ 个内置信号函数
n.get_signal_template("cxt_first_buy_V221126") # -> '{freq}_D{di}B_BUY1V221126'
```

信号配置（`signals_config`）与所需周期由 czsc 根据 `positions` 中的信号自动推导，无需手写。

## 免责声明

本项目仅用于学习与研究，示例策略不构成任何投资建议。

# tradingview-pinescript-indicators · 中文使用说明

> TradingView Pine Script 技术指标脚本合集，按指标类别分目录整理，供图表分析脚本开发者参考与取用。
>
> 来源仓库：https://github.com/zexiwenyi/tradingview-pinescript-indicators ｜ 可见性：公开 ｜ 主分支：master
> 最后同步：2026-06-21 ｜ 文件数：223

## 一、这是什么

`tradingview-pinescript-indicators` 是一组用 Pine Script 为 TradingView 平台编写的技术指标集合。原 README 很短，只给出项目定位、作者联系方式与指标/服务链接；仓库主体是 223 个按类别组织的脚本文件，覆盖通道、均线、震荡、波动率、成交量、止损等常见技术分析方向。本仓库是面向 TradingView 平台的指标脚本集合副本，而非自研交易系统。

## 二、核心机制

- **技术路线**：全部脚本使用 TradingView 的 Pine Script 编写，运行在 TradingView 图表与 Pine Editor 环境中，而非独立的 Python/后端程序。
- **按类别组织**：脚本按指标类型分目录存放，便于按分析需求查找（如均线类看 `movings`，震荡类看 `oscillators`）。
- **指标与工具并存**：除经典指标外，还包含 `highlighters`（图表高亮）、`trailing_stops`（移动止损）、`utils`（通用工具）等实用脚本。
- **研究类脚本**：`research/` 目录用于研究性脚本，与可直接用于图表的指标区分开。
- **作者与服务**：原 README 署名作者为 `@everget`（Telegram `@alex_everget`），并列出免费/付费指标清单链接；仓库本体不含自动交易或回测框架。

## 三、目录结构

```
tradingview-pinescript-indicators/
├── bands_and_channels/   # 通道与布林带类指标
├── highlighters/         # 图表高亮 / 视觉标记脚本
├── movings/              # 移动均线类指标
├── oscillators/          # 震荡指标（如 RSI、MACD 类）
├── research/             # 研究性脚本
├── statistics/           # 统计分析类指标
├── trailing_stops/       # 移动止损脚本
├── utils/                # 通用工具脚本
├── volatility/           # 波动率类指标
├── volume/               # 成交量类指标
├── .gitignore            # Git 忽略规则
├── LICENSE               # 许可证
└── README.md             # 原说明（含作者与服务链接）
```

## 四、使用步骤

原 README 未提供命令行安装步骤；Pine Script 脚本通常按以下方式使用：

1. 在本仓库按目录找到需要的指标脚本（`.pine` 文件）。
2. 打开 TradingView → Pine Editor，将脚本内容粘贴进去，或把文件上传到 TradingView 脚本空间。
3. 在图表上"添加到图表"即可查看指标输出；按需要调整脚本输入参数。

仓库中不含 `pip`/`npm` 等依赖安装命令，也无需本地编译。

## 五、注意事项

- **平台依赖**：脚本是 Pine Script，必须运行在 TradingView 图表环境中；本仓库未提供脱离 TradingView 的运行时。
- **上游关系**：原 README 明确指向 TradingView 平台与作者 `@everget`，未列出明确的 GitHub 上游仓库链接；本仓库为指标脚本集合副本，引用请保留原作者署名并遵循仓库 LICENSE。
- **风险提示**：技术指标仅用于行情观察与研究，不构成投资建议；实盘前请自行充分验证，谨慎实盘。
- **文档完整性**：原 README 仅约 485 字符，除定位与作者信息外主要是免费/付费指标清单和合作推广链接；各脚本的具体参数与用法未逐一说明，本说明基于目录分类与描述提炼，细节请查阅具体脚本源码。

## 六、相关链接

- 原仓库：https://github.com/zexiwenyi/tradingview-pinescript-indicators
- 作者 TradingView 主页：https://www.tradingview.com/u/everget/
- 作者 Telegram：https://t.me/alex_everget

# Community WorkBuddy research examples

Six developer-authored GitHub projects describe ways to use WorkBuddy for investment research or connect it to research tools. This index links to their original work and summarizes the task each author documented. It does not reproduce their articles or code.

> **Disclosure:** This index is maintained by someone working on Tencent WorkBuddy growth. The projects are independently authored; inclusion is not a claim that an author endorses every WorkBuddy feature. The linked results and measurements are the authors' reports and have not been independently rerun for this index. Links reviewed on 2026-12-22.

> **Research only:** These examples are not investment advice. Check data permissions, market timestamps, adjustments, formulas, and source documents before relying on a result.

## Published examples

### MD Shaghaf — Micron stock research

- **Original:** [WorkBuddy MU Stock Research](https://github.com/mdshaghaf/workbuddy-mu-stock-research)
- **Published workflow:** Uses WorkBuddy to organize public information on Micron, compare semiconductor companies, record prompts, and publish a research PDF.
- **Read it for:** A research question, prompts, output, and limitations in one repository. Verify the financial figures and data dates against their primary sources before reuse.

### Hari — India market-data MCP

- **Original:** [India Quant Research MCP guide](https://github.com/hari2353/india-quant-research/blob/main/mcp/README.md)
- **Published workflow:** Documents a read-only market-data MCP server and how to add its command and arguments to WorkBuddy's MCP settings.
- **Read it for:** The integration pattern and tool boundary. The repository documents configuration; it is not a WorkBuddy-generated investment report.

### Dennis Kim — Hong Kong and US investing assistant guide

- **Original:** [English guide](https://github.com/gameworkerkim/vibe-investing/blob/main/02.Investment%20Idea%20Column/AI-Quant/WorkBuddy_EN.md) · [Korean guide](https://github.com/gameworkerkim/vibe-investing/blob/main/02.Investment%20Idea%20Column/AI-Quant/WorkBuddy_KR.md)
- **Published workflow:** Describes an assistant built around WorkBuddy, Futu MCP, and Hy4 preview, including setup, tool roles, and limitations.
- **Read it for:** A bilingual architecture and setup reference. The guide combines the author's analysis with public documentation; do not treat every described step as an independently verified live test.

### Yerzhan Panayev — corporate-action data and option pricing

- **Original:** [0700.HK calibration case study](https://github.com/Yerzhan2208/stochastic-derivatives-engine/blob/main/docs/workbuddy_calibration_write_up.md)
- **Published workflow:** Pulls unadjusted and forward-adjusted 0700.HK daily bars through WorkBuddy and a Futu/moomoo connector, then feeds the series into the author's option-pricing engine.
- **Read it for:** The adjustment-basis check and how a data choice changes a downstream calculation. The pricing figures are the author's reported results; reproduce the data and engine run before citing them as verified.

### Talha Gürler — quantitative MCP tools

- **Original:** [StockPredictionPro WorkBuddy workflow](https://github.com/talha4111/StockPredictionPro)
- **Published workflow:** The author describes a live WorkBuddy and Hy4 preview session calling four local MCP tools for regime, stock snapshot, earnings, and FIFO lot checks.
- **Read it for:** A multi-tool integration with explicit tool outputs and risk checks. Tool results and the test status are reported by the author.

### Joseph Chen — Hong Kong market-data audit and backtest

- **Original:** [QTrader WorkBuddy walkthrough](https://github.com/josephchenhk/qtrader/blob/master/README-WORKBUDDY.md)
- **Published workflow:** Links two WorkBuddy sessions: an HK.01157 bar-timestamp audit and an HK.00700 backtest using Futu MCP and atabet-trader.
- **Read it for:** Checks for trading-session gaps, time zones, corporate-action data, lot sizes, fees, and a benchmark chart that required correction. The article distinguishes the open QTrader repository from its successor atabet-trader.

## Use the originals

Open the linked project for the author's full instructions, data and license. A repository being listed here does not grant permission to copy its code, report, or images into another project. If you reproduce a workflow, cite the author and document your own inputs, tool access, versions, and results.

[Get WorkBuddy](https://www.tencentcloud.com/act/pro/workbuddy?fromSource=intl.25923850.25923850.25923850&utm_medium=cpc&utm_id=intl.25923850.25923850.25923850)

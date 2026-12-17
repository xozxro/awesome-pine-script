# Awesome Pine Script [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Curated links for writing, testing and running Pine Script, the language behind TradingView indicators and strategies.

Every link here was opened and read before it went in. Descriptions say what the page or repo says it does. Last checked: 2026-12-17.

Pine Script v6 is current. Many older scripts are v4 or v5, so there's a section on moving between versions.

## Contents

- [Official docs](#official-docs)
- [Learning](#learning)
- [Moving between versions](#moving-between-versions)
- [Open-source indicators and strategies](#open-source-indicators-and-strategies)
- [Run Pine outside TradingView](#run-pine-outside-tradingview)
- [Editors and checkers](#editors-and-checkers)
- [Other lists](#other-lists)
- [Contributing](#contributing)

## Official docs

- [Pine Script User Manual (v6)](https://www.tradingview.com/pine-script-docs/) - TradingView's manual: primer, language, concepts, writing and migration guides.
- [Language reference (v6)](https://www.tradingview.com/pine-script-reference/v6/) - Every built-in function, variable, type and keyword.
- [Release notes](https://www.tradingview.com/pine-script-docs/release-notes/) - What changed in each Pine update, newest first.
- [Execution model](https://www.tradingview.com/pine-script-docs/language/execution-model/) - How a script runs bar by bar. Read this before you debug anything odd.
- [Repainting](https://www.tradingview.com/pine-script-docs/concepts/repainting/) - Why a script can show different results live and on history.
- [Libraries](https://www.tradingview.com/pine-script-docs/concepts/libraries/) - How to write and import Pine libraries.
- [Debugging](https://www.tradingview.com/pine-script-docs/writing/debugging/) - Tools and habits for finding what a script is doing.
- [Style guide](https://www.tradingview.com/pine-script-docs/writing/style-guide/) - Naming and layout conventions for readable scripts.
- [TradingView community scripts](https://www.tradingview.com/scripts/) - Public indicators, strategies and libraries from TradingView users.
- [Editors' picks](https://www.tradingview.com/scripts/editors-picks/) - Scripts TradingView features.

## Learning

- [First steps](https://www.tradingview.com/pine-script-docs/primer/first-steps/) - The manual's starting page: write and add your first script.
- [PineCoders: Learning Pine Script roadmap](https://www.pinecoders.com/learning_pine_roadmap/) - A reading order for newcomers.
- [PineCoders: FAQ & Code](https://www.pinecoders.com/faq_and_code/) - Common questions with code, long and worth searching.
- [PineCoders: Resources](https://www.pinecoders.com/resources/) - Their list of Pine tools and references.
- [PineCoders: how to write script descriptions](https://www.pinecoders.com/techniques/script_description/) - Format a published script so people can use it.
- [PineCoders on TradingView](https://www.tradingview.com/u/PineCoders/) - The PineCoders profile and its published scripts.
- [TradingView Wizards](https://www.tradingview.com/wizards/) - TradingView's page on top Pine coders and contributors.
- [Sidechair: Pine Script docs and guides](https://sidechair.trading/pine/docs?ref=gh-awesome) - A v6 reference with examples you can run in the browser, plus guides on alerts, `strategy.entry`, multi-timeframe code, repainting and common errors. Made by the Sidechair team.

## Moving between versions

- [To Pine Script version 6](https://www.tradingview.com/pine-script-docs/migration-guides/to-pine-version-6/) - TradingView's v5 to v6 migration guide.
- [To Pine Script version 5](https://www.tradingview.com/pine-script-docs/migration-guides/to-pine-version-5/) - The v4 to v5 guide.
- [Sidechair: Pine Script v5 to v6](https://sidechair.trading/pine/docs/guide/pine-script-v5-to-v6?ref=gh-awesome) - A short guide to what v6 changes. Made by the Sidechair team.
- [Sidechair: Pine Script Version Checker](https://sidechair.trading/pine-version-checker?ref=gh-awesome) - Paste a script and see whether it's v4, v5 or v6 and what to change to reach v6. It reads text only and doesn't compile or run the script. Made by the Sidechair team.

## Open-source indicators and strategies

- [everget/tradingview-pinescript-indicators](https://github.com/everget/tradingview-pinescript-indicators) - A large collection of technical indicators in Pine Script. GPL-3.0.
- [Alorse/pinescript-strategies](https://github.com/Alorse/pinescript-strategies) - Indicators, strategies and alert scripts in Pine v4 and v5. Its README says CI checks syntax and backtests the v5 strategies on a saved BTCUSDT snapshot.
- [pinecoders/pine-utils](https://github.com/pinecoders/pine-utils) - Reusable snippets and tips from PineCoders. Last updated in 2019, so the syntax is old; use it for ideas.
- [xozxro/pine-script-examples](https://github.com/xozxro/pine-script-examples?ref=gh-awesome) - 25 indicators and 8 strategies in Pine v6, each with a guide and a one-click link into a browser editor. MIT. Made by the Sidechair team.

## Run Pine outside TradingView

These projects run or parse Pine code in other languages. Check each project's licence before you build on it.

- [LuxAlgo/PineTS](https://github.com/LuxAlgo/PineTS) - A TypeScript runtime that runs v5 and v6 source in Node.js and the browser. AGPL-3.0.
- [LuxAlgo/pinets-cli](https://github.com/LuxAlgo/pinets-cli) - Run Pine indicators from the command line, built on PineTS. AGPL-3.0.
- [PyneSys/pynecore](https://github.com/PyneSys/pynecore) - Pine-style trading code in Python, with Pine's bar-by-bar semantics. Apache-2.0.
- [be-thomas/OpenPineScript](https://github.com/be-thomas/OpenPineScript) - An engine that runs Pine v1 to v6 locally; also on npm and PyPI. GPL-3.0.
- [pineforge-4pass/pineforge-engine](https://github.com/pineforge-4pass/pineforge-engine) - A C++17 backtesting engine; a separate codegen turns Pine into C++. Apache-2.0.
- [elbakramer/pynescript](https://github.com/elbakramer/pynescript) - Parse Pine into an AST in Python and unparse it back to Pine. LGPL-3.0.

## Editors and checkers

- [Sidechair: Pine Editor](https://sidechair.trading/pine?ref=gh-awesome) - Write, check and backtest Pine Script v6 on live charts in your browser. Its page says most v5 and v6 indicators run as written, and the Strategy Tester reports net profit, max drawdown, Sharpe ratio and every trade. No account needed to write and run. Hosted, not open source. Made by the Sidechair team.
- [Sidechair: Pine Script Lie Detector](https://sidechair.trading/pine/lie-detector?ref=gh-awesome) - Paste a strategy and it flags what can flatter a TradingView backtest: lookahead, repainting, free fills and overfitting tells. The page lists 25 checks and says your script is checked, then dropped. Made by the Sidechair team.
- [Pine Script Syntax Highlighter](https://github.com/yankikucuk/pine-script-syntax-highlighter) - A VS Code extension for Pine v6: completion, hover docs, formatting, offline checks and snippets. MIT.
- [arturoabreuhd/pinescript-ai](https://github.com/arturoabreuhd/pinescript-ai) - A self-hosted Pine v6 generator. You bring your own LLM key, and it validates the code it writes. MIT.

## Other lists

- [pAulseperformance/awesome-pinescript](https://github.com/pAulseperformance/awesome-pinescript) - A broad collection of Pine Script resources.
- [tradingview/awesome-tradingview](https://github.com/tradingview/awesome-tradingview) - Awesome things around TradingView: widgets, the charting library and lightweight-charts.
- [just-nilux/awesome-tradingview](https://github.com/just-nilux/awesome-tradingview) - Strategies, indicators and alert scripts for trading bots. Last updated in 2023.

## Contributing

Add a link with a pull request. See [CONTRIBUTING.md](CONTRIBUTING.md).

## About this list

Kept by [xozxro](https://github.com/xozxro). Entries marked "Made by the Sidechair team" are ours, listed on the same terms as everything else. Open an issue if one reads as promotion.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

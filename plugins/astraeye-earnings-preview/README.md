# AstraEye Earnings Preview

A Claude plugin that prepares an earnings preview for a U.S. stock from [AstraEye Labs](https://astraeyelabs.io) research, through the AstraEye Labs connector (remote MCP server `https://astraeyelabs.io/mcp`).

An earnings preview here is research on one U.S. stock before its earnings report: the next report date and whether the company has announced it, how far the stock moved on the first session after its past reports, how long each move took to settle, and the Volatility Outlook's forecast of how much its price may move, never which way. Figures are computed in code by AstraEye Labs from licensed market data and named public sources, and each report lists the data sources it used.

## Install

In Claude Code:

```
/plugin install astraeye-earnings-preview --marketplace alexeykovalyov/astraeye-labs-mcp
```

On claude.ai and in Cowork, add it from the plugin directory once it is listed there.

## Use it

1. Add the plugin, then connect its AstraEye Labs connector and sign in to your AstraEye Labs account when it asks. An account is needed; a free plan is available.
2. Ask, for example: "Prepare an earnings preview for Nvidia from AstraEye Labs."
3. Claude looks the stock up, reads your earnings calendar, and reads the newest Earnings Radar report for the stock. If Earnings Radar is not on for that stock, Claude asks whether to turn it on, and turns it on only after you say yes. AstraEye then prepares research on the trading day before each report date the company announces and again after the report, and emails each one to you.

Guide: [Earnings preview for a U.S. stock inside ChatGPT or Claude](https://astraeyelabs.io/guides/earnings-preview-in-chatgpt-and-claude).

## Data

The plugin itself stores nothing and runs no code. It contains one skill (instructions for Claude) and the address of the AstraEye Labs connector. When you use it, Claude sends the stock names you ask about and its tool calls to AstraEye Labs over your own signed-in connection, and reads back your earnings calendar and research reports. It sends nothing to any other service. Privacy policy: [astraeyelabs.io/privacy](https://astraeyelabs.io/privacy). Support: support@astraeyelabs.io.

## Not advice

AstraEye Labs research is informational and educational only. It is impersonal and descriptive, it is not investment advice, and it never says what to buy, sell or hold. For users 18 and over; not available in every jurisdiction. AstraEye Labs LLC, Texas.

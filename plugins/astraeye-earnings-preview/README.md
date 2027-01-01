# AstraEye Earnings Preview

A Claude plugin that prepares an earnings preview for a U.S. stock from [AstraEye Labs](https://astraeyelabs.io) research.

An earnings preview here is research on one U.S. stock before its earnings report: the next report date and whether the company has announced it, how far the stock moved on the first session after its past reports, how long each move took to settle, and the Volatility Outlook's forecast of how much its price may move, never which way. Figures are computed in code by AstraEye Labs from licensed market data and named public sources, and each report lists the data sources it used.

## What it does

When you ask Claude for an earnings preview, for example "Prepare an earnings preview for Nvidia from AstraEye Labs.", Claude looks the stock up, reads your earnings calendar and reads the newest Earnings Radar report for the stock. If Earnings Radar is not on for that stock, Claude asks before turning it on. AstraEye then prepares research on the trading day before each report date the company announces and again after the report, and emails each one to you. The research comes from your AstraEye Labs account, and a free plan is available.

Guide: [Earnings preview for a U.S. stock inside ChatGPT or Claude](https://astraeyelabs.io/guides/earnings-preview-in-chatgpt-and-claude).

## Data

The plugin itself stores nothing. It contains one skill (instructions for Claude) and a reference to the AstraEye Labs connector. When you use it, Claude sends the stock names you ask about and its tool calls to AstraEye Labs on your behalf, and reads back your earnings calendar and research reports. It sends nothing to any other service. Privacy policy: [astraeyelabs.io/privacy](https://astraeyelabs.io/privacy). Support: [astraeyelabs.io/contact](https://astraeyelabs.io/contact).

## Not advice

AstraEye Labs research is informational and educational only. It is impersonal and descriptive, it is not investment advice, and it never says what to buy, sell or hold. For users 18 and over; not available in every jurisdiction. AstraEye Labs LLC, Texas.

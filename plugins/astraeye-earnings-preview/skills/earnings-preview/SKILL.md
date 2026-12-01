---
name: earnings-preview
description: Prepare an earnings preview for a U.S. stock from AstraEye Labs research. Use when the user asks for an earnings preview, wants to get ready for a company's upcoming earnings report, or asks how far a U.S. stock moved after its past earnings reports. Reads the next report date, the moves after past reports, how long each took to settle and the Volatility Outlook through the AstraEye Labs connector, with each report's data sources. Never says buy, sell or hold.
---

# Earnings preview from AstraEye Labs

An earnings preview here is research on one U.S. stock before its earnings report: when it reports, how far it moved on the first session after its past reports, how long each move took to settle, and the Volatility Outlook's forecast of how much its price may move, never which way. It is impersonal research from AstraEye Labs, the same for every reader of the stock. Use the AstraEye Labs connector's tools for every figure; do not compute or recall figures yourself.

## Steps

1. Find the stock with `find_assets`, using the name or ticker the user gave. If several assets share the name, ask the user which one they mean. Earnings previews are for U.S. stocks: an ETF or a coin has no earnings report, so say so and stop.
2. Read `get_earnings_calendar`. If the stock is on the user's Earnings Radar, give its next report date and say whether it is **announced** (the company said so) or **projected** (estimated from the company's past schedule, so it can still move). AstraEye prepares research on the trading day before an announced date.
3. For a stock on Earnings Radar, the calendar's `figuresAreIn` names the newest reports that hold its figures (Earnings Moves from Past Reports and the Volatility Outlook, each in an Earnings Radar report or a report in AstraEye's public research library), and `deliveredReports` lists the Earnings Radar reports sent before and after each company report. Read those reports with `get_research_report` by their `reportId`, the newest report before an upcoming announced date first, and present: the report date, the first-session moves after past reports, how long each move took to settle, the Volatility Outlook, the data sources and what the data could not show, and the link to each report's page in AstraEye. Give the figures as the reports state them, and say which report each comes from and its date.
4. If the stock is not on Earnings Radar and the `find_assets` result carries a `nextStep` for Earnings Radar, ask the user whether to turn it on, and call `turn_on_earnings_radar` only after they say yes. Tell them what it does: AstraEye prepares research on the trading day before each report date the company announces and again after the report, and emails each one to them. Meanwhile, `list_public_reports` with the stock's ticker lists any report on it in AstraEye's public research library; read a recent one with `get_research_report` if the user wants it.
5. If a tool answers that the user's plan does not include something, pass on its sentence and link as given, and add no price or plan name of your own.

## Rules

- Do not add a direction, a price target, a rating or a recommendation of your own, and never say buy, sell or hold. A report date is a calendar fact, not a forecast.
- State only figures that a report or a tool returned, each with where it came from.
- Charts and tables stay in AstraEye: give the report's link for them.
- End with: Informational research from AstraEye Labs, not investment advice.

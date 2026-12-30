# Empirical macroeconomics of Paraguay: a research agenda

The views expressed are those of the author and do not necessarily reflect those of the Central Bank of Paraguay.

## What it does

Version 1.1.0 (21 December 2026); later changes are listed as unreleased in [`CHANGELOG.md`](CHANGELOG.md).

This repository presents an empirical research agenda on the Paraguayan economy by Juan Manuel Gonzalez Masulli, an applied macroeconomist working on monetary policy, financial conditions and climate-related risk. It contains no code and no data: it describes the questions, the methods and the current status of each line of work.

Paraguay is a small, open, commodity-exporting economy with a partially dollarized financial system and an inflation-targeting central bank. Rain-fed agriculture, river logistics and the policies of larger neighbors shape its cycle. The agenda asks how external, climate and policy shocks reach prices, credit and activity in that setting, and what published data can and cannot identify. Across lines, the approach favors explicit inference, out-of-sample evaluation and a clear separation between description, association and causal claims.

### Public pieces

| Piece | What it is | Repository |
|---|---|---|
| Does Climate Information Improve Inflation Risk Forecasts? Evidence and Limits from Paraguay | Working Paper, slides and replication package on whether climate information improves forecasts of inflation risk | [paraguay-climate-inflation](https://github.com/Juan-Gonzalez-M/paraguay-climate-inflation) |
| How Much Does the Exchange Rate Move Credit Growth? Valuation Effects in Paraguay's Private Credit | Working Paper and replication package on how exchange-rate valuation shapes measured credit growth in a partly dollarized banking system | [paraguay-credit-valuation-effects](https://github.com/Juan-Gonzalez-M/paraguay-credit-valuation-effects) |
| When Imports from the Dominant Origin Fall: Reallocation and Total Volume in Paraguay's Fertilizer Imports | Preliminary Research Brief with slides and code: a descriptive study of substitution across origins in fertilizer imports | [paraguay-external-sector-research](https://github.com/Juan-Gonzalez-M/paraguay-external-sector-research) |
| Paraguay Macro Database | Reproducible pipeline that turns official Paraguayan statistical publications into a versioned, queryable database (code and documentation only; users obtain the publications themselves) | [paraguay-macro-database](https://github.com/Juan-Gonzalez-M/paraguay-macro-database) |
| Climate and Paraguayan soybean | Three Preliminary Research Briefs with slides and code: drought, heat and departmental yields; a retrospective backtest of index-insurance contracts; and droughts, low river levels and soybean harvests since 1981 (earlier version archived in [paraguay-agri-index-insurance](https://github.com/Juan-Gonzalez-M/paraguay-agri-index-insurance)) | [paraguay-climate-agriculture-research](https://github.com/Juan-Gonzalez-M/paraguay-climate-agriculture-research) |
| Family Remittances to Paraguay by Country of Origin: Measuring a Monthly Central Bank Series | Preliminary Research Brief with slides and code: measurement checks on the recorded family remittance series, its unexplained 2011 level shift, and a retrospective forecast evaluation for remittances from Spain | [paraguay-fiscal-remittances-research](https://github.com/Juan-Gonzalez-M/paraguay-fiscal-remittances-research) |

### Themes

| Theme | Central question |
|---|---|
| [Climate, agricultural production, prices and risk](themes/01-climate-agriculture-risk.md) | How do weather, ENSO and river conditions reach crop yields, food prices and exports, and can climate information support transparent risk-transfer instruments? |
| [Monetary policy, transmission and payments](themes/02-monetary-policy-payments.md) | How do policy decisions relate to market expectations and rates, and how is the payment system changing? |
| [Exchange rate and external shocks](themes/03-exchange-rate-external.md) | How do global and regional shocks reach the guaraní, and what can published data identify about exchange-rate behavior? |
| [Banking and dollarization](themes/04-banking-dollarization.md) | How do the currency composition of the banking system and external dollar shocks shape credit and its pricing? |
| [Inflation, prices and expectations](themes/05-inflation-expectations.md) | How well anchored are inflation expectations, how do price shocks reach them, and what does central bank communication add? |
| [Fiscal policy, public payments and remittances](themes/06-fiscal-payments-remittances.md) | How do measurement choices shape what can be learned about the fiscal stance, public payment behavior and household income flows? |

### How to read the theme pages

Each theme page gives a short motivation and a table of research lines. When a piece has been delivered and related work is still in progress, the two are listed as separate rows. Data are described by type of source only. Status is one of:

- `published`: appeared in a peer-reviewed outlet;
- `working paper`: complete paper with a public replication repository;
- `research brief`: preliminary brief with slides and code in a public repository;
- `draft`: a written draft exists;
- `in progress`: analysis under way, no public draft yet;
- `planned`: designed but not started.

The pages state questions and methods, not findings. Results are reported only in the public pieces above.

## Reproduce

Nothing to run: this repository contains no code. Each public piece is reproduced from its own repository.

## Data

None: this repository contains no data.

## Repository structure

`themes/` one page per theme · `CHANGELOG.md` · `CITATION.cff` · `LICENSE`.

## Citation and licence

See `CITATION.cff`. Text licensed under [CC BY 4.0](LICENSE).

## Use of AI tools

AI tools assisted with writing and reviewing the text.

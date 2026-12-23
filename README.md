# TTFM-Gxt-CRT-ICT-AIO-JEsuite
# HTF Suite AIO(ALL IN ONE)

An all-in-one higher-timeframe (HTF) indicator for TradingView, written in **Pine Script v6**. It is built for traders who work with **TTFM, GxT, CRT and ICT** concepts: HTF candle profiling, C2 closures, CISD, SMT/PSP and liquidity, all on one chart.

<img width="1836" height="654" alt="image" src="https://github.com/user-attachments/assets/449e186b-2bdd-46f0-90b2-e3dfe43de188" />
<img width="1909" height="1003" alt="image" src="https://github.com/user-attachments/assets/178c0d1b-cd47-4eb6-85dc-70991a340213" />

<img width="1909" height="1003" alt="image" src="https://github.com/user-attachments/assets/7971eb79-df71-4b5b-a15b-7c401df2bd6a" />

## Video
 
▶ **[Watch the video on X](https://x.com/JustExecution/status/2134925513743610230)**

## Contents

- [Features](#features)
- [Installation](#installation)
- [Timeframe alignment](#timeframe-alignment)
- [The model](#the-model)
- [Bias and profiling](#bias-and-profiling)
- [SMT, PSP and 2-stage](#smt-psp-and-2-stage)
- [Liquidity, levels and gaps](#liquidity-levels-and-gaps)
- [Alerts](#alerts)
- [Settings reference](#settings-reference)
- [Notes and limitations](#notes-and-limitations)
- [Disclaimer](#disclaimer)

## Features

| Feature | What it does |
|---|---|
| Multi-HTF candle decks | Lower, model and profile timeframe candles drawn to the right of price |
| C1 / C2 / C3 / C4 | Marks sweep formations, C2 closures and the phases that follow |
| CISD and C-CISD | Early (live) CISD, confirmed CISD and continuation CISD |
| Bias engine | Automatic HTF candle profiling, or a manual bullish / bearish / neutral filter |
| SMT | HTF candle SMT on the decks and on the chart, including multi-candle lookback |
| PSP and 2-stage SMT | Grades formations by cracks in correlation |
| HTF FVG | Fair value gaps from each aligned timeframe |
| Liquidity | BSL / SSL, PDH / PDL, PWH / PWL and session highs / lows, merged into one line set |
| Projections | Deviation levels from the CISD leg |
| Info panel and status chip | Symbol, model, countdown, bias and SMT pairs |

## Installation

1. Open TradingView and go to the **Pine Editor**.
2. Paste the source code and click **Save**.
3. Click **Add to chart**.
4. Open the indicator settings. Several overlays are **off by default** (see [Settings reference](#settings-reference)).

## Timeframe alignment

The timeframes are selected automatically from your chart timeframe.

| Chart | Lower (HTF3) | Model (HTF1) | Profile (HTF2) |
|---|---|---|---|
| 1m | 5m | 15m | 1H |
| 2m | 5m | 20m | 1H |
| 3m | 15m | 30m | 4H |
| **5m** | **30m** | **1H** | **4H** |
| 15m | 1H | 4H | 1D |
| 30m | 4H | 6H | 1D |
| 1H | 4H | 1D | 1W |
| 2H | 4H | 2D | 1W |
| 3H | 4H | 3D | 1W |
| 4H | 1D | 1W | 1M |
| 8H | 1D | 2W | 1M |
| 12H | 1D | 3W | 1M |
| 1D | 1W | 1M | 3M |
| 1W | none | 3M | none |
| 2W | none | 6M | none |
| 3W | none | 9M | none |
| 1M | none | 12M | none |

On screen the decks run left to right: **lower, model, profile**.

### Futures-style 4H candles on CFD, forex and index feeds

CFD and forex feeds often build 4H candles at different hours than futures. **Align 4H to Futures Session** rebuilds 2H to 12H candles from chart bars, anchored at 18:00 New York time by default. In `Auto` it applies to CFD, forex and index symbols on charts of 1H or lower, so their 4H candles open at 18, 22, 2, 6, 10 and 14, as on NQ, ES and GC.

## The model

### 1. C1 sweep and C2 closure

- **Bullish C2:** the candle takes the low of C1 and closes back above it.
- **Bearish C2:** the candle takes the high of C1 and closes back below it.

Once the C2 candle closes, the indicator labels C1 and C2, draws the sweep line and opens the C3 phase.

### 2. CISD (Change in State of Delivery)

The CISD level is the open of the run of opposing candles that pushed into the HTF candle's extreme.

- **Early CISD** (dashed): a live preview, shown when price closes back through the level.
- **CISD** (solid): confirmed for the C2 setup.
- **Continuation CISD (C-CISD):** further same-direction CISDs after the model CISD, through C4. The swing must have traded into a same-direction FVG or taken an earlier untaken swing, and price must then close through the level. A dot marks the protected swing and turns grey once price takes it.

### 3. C3 and C4 phases

- A **T-Spot box** and equilibrium line are drawn from the midpoint of the previous HTF candle.
- **XC2** means price took the C2 extreme, so the setup has failed.
- **XC4** means a candle closed beyond the far side of the C4 box.

### 4. SMT + CISD (C3 closure type)

If your symbol did not sweep C1 but a correlated market did, a CISD on your symbol can still qualify the setup. This draws the early CISD and live projections. Controlled by **SMT Setups**.

### 5. Projections

Deviation levels measured from the CISD leg. Default values are `-1, -2, -2.5, -4, -4.5`, measured by wick or body.

## Bias and profiling

In `Auto` mode, the latest decisive candle on the profile timeframe (or the model timeframe, if selected) sets the direction. Only setups that agree with the bias are drawn.

| Status | Meaning |
|---|---|
| `C2?` | Live C2 that has not closed yet (only when **Require Candle Close** is off) |
| `C2 · WAIT CISD` | C2 closed, waiting for a lower-timeframe CISD |
| `C3 PHASE` / `C4 PHASE` | The candle after C2, and the one after that |
| `CONTINUATION` | A later candle while the C2 is still holding |
| `EXPANSION` | A close beyond the previous candle's high or low |
| `WAIT 2-STAGE` | Reversal blocked until a 2-stage crack appears (optional filter) |
| `MODEL CONFLICT` | Model and profile timeframes disagree (optional filter) |
| `NO PHASE` | No decisive candle |

By default, a C2 counts only after a CISD confirms on the validation timeframe (15m for a 4H profile, 5m for a 1H profile). A C2 is cancelled if a later candle takes its extreme.

You can also set the bias manually to `Bullish`, `Bearish` or `Neutral`.

## SMT, PSP and 2-stage

### Correlated pairs

`Auto` picks pairs from the chart symbol. `Manual` lets you enter your own and mark any as inverse. Choose **Dyad** (one comparison market) or **Triad** (two or three, depending on mode).

| Chart symbol | Compared with |
|---|---|
| NQ / MNQ | ES, YM (or micros) |
| ES / MES | NQ, YM (or micros) |
| YM / MYM | ES, NQ (or micros) |
| RTY / M2K | ES / MES |
| GC / SI | Each other |
| MGC / SIL | Each other |
| CME BTC / ETH | Each other |
| EURUSD / GBPUSD | Each other |
| NAS100 / US500 / US30 | The other two indices |
| XAUUSD / XAGUSD | Each other |
| Crypto BTC / ETH | Each other |

Stocks have no automatic pairs. Use `Manual` mode.

### Definitions used by the indicator

- **SMT:** one market takes a previous high or low and a correlated market does not. It can compare against the previous candle or a swing up to N candles back (default 10).
- **PSP:** correlated markets close the same HTF candle in opposite colours. Only closed candles count.
- **2-stage:** at least two cracks in correlation, with at least one being an SMT. Shown with a `★`.

**PSP / 2-Stage Filter** dims the deck labels of setups that do not meet your chosen requirement.

## Liquidity, levels and gaps

**Liquidity** sources share one registry. Levels within a set number of ticks merge into a single line with a combined label, for example `4H BSL+AH+PDH`. Swept levels change to a dotted style.

- BSL / SSL from the chart timeframe and HTF1 / HTF2 / HTF3
- Previous day high / low (PDH / PDL) and previous week high / low (PWH / PWL), intraday charts only, with the day starting at 6 PM or midnight
- Session highs / lows, on charts of 15m or lower, shown as lines, boxes or both

| Session label | Default time (New York) |
|---|---|
| `A` | 20:00 to 00:00 |
| `L` | 02:00 to 07:00 |
| `NY` | 09:30 to 11:00 |

**FVGs** can be shown for the lower, model, profile and chart timeframes, on the chart, on the decks or both. A chart FVG zone is removed when a candle of its timeframe closes through it.

## Alerts

1. Keep **Alerts?** turned on in the settings.
2. Right-click the indicator and choose **Add alert on this indicator**.
3. Create the alert. Messages come from the script, so the dialog's message box is ignored.

| Alert | Default |
|---|---|
| CISD and continuation CISD | On |
| C2 formed | On |
| C2 closure with custom message (replaces C2 formed) | Off |
| Early CISD | Off |
| Profile timeframe (HTF2) C2 | Off |
| 2-stage SMT | Off |

Haven't worked on Alerts ( use claude to configure the alerts as per your need)
The custom C2 message supports `{side}` and `{ticker}`.

## Settings reference

| Group | Controls |
|---|---|
| 00 Look & Feel | Text colour, monospaced font |
| 01 Core | Alerts, setup history, early CISD |
| 01b Bias & Filter | Bias mode, validation, filters, status chip |
| 02 HTF Deck | Candle count, spacing, 4H alignment, colours |
| 03 Deck Signals | FVG display, C1 / C2 / C3 labels |
| 04 Model Ink | Sweep, CISD, equilibrium and T-Spot styling |
| 05 Projections | Levels and method |
| 06 Liquidity | BSL / SSL sources, merging, swept levels |
| 07 Gaps | HTF and chart FVGs |
| 08 Levels | PDH / PDL, PWH / PWL, sessions |
| 09 SMT Pairs | Auto or manual correlated markets |
| 11 SMT HTF · PSP | Deck and chart SMT, PSP, 2-stage |
| 12 Panel | Info table |

**Off by default, turn on if you want them:**

- Every BSL / SSL source (06)
- PDH / PDL, PWH / PWL and sessions (08: **Enable PD/PW + Sessions**, then each session)
- Every FVG timeframe (07)

## Notes and limitations

- Live elements (forming candles, early CISD, `C2?`, live SMT) can change or disappear until the candle closes.
- **Known issue:** on feeds that do not use the rebuilt session candles, HTF FVG zones drawn on the chart can differ between historical and real-time bars. Treat historical zones with caution.
- History is set to 1 past setup by default. Set it to 0 to keep all of them, subject to TradingView's drawing limits.
- Older lines, boxes and labels may be removed when TradingView's limit of 500 per type is reached.

## Disclaimer

This indicator is for education and analysis only. It is not financial advice and does not guarantee any result. Test it yourself and manage your own risk.

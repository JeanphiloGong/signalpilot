# SignalPilot

SignalPilot is an agent-assisted trading workspace for turning market evidence into validated trading plans and deterministic Freqtrade execution.

## Planned flow

```text
market evidence → agent analysis → structured trade plan → risk gate → Freqtrade → exchange
```

The first target is a dry-run workflow for closed 5-minute candle strategies. A plan may express conditions such as two closed candles holding above a level, a later pullback, a fixed entry amount, and a required stop-loss.

## Current status

The repository is at the initial planning checkpoint. The first implementation will define the trade-plan contract, risk checks, and Freqtrade adapter before connecting live credentials.

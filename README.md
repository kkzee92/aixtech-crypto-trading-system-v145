# AIxTech Crypto Trading System v145

> Enhanced paper-only automated cryptocurrency trading information system with advanced multi-factor adaptive strategies per asset class (incl. enhanced Donchian, multi-horizon, adaptive weighting, Chande Momentum Oscillator proxy, refined indicators from prior versions), and strengthened zero-trust cyber and data security architecture with expanded redaction, multi-stat + correlation + autocorrelation + velocity anomaly detection, improved Merkle audits, HMAC with rotation sim, and AI-agent harness principles for safe development.

**Disclaimer:** Research and educational purposes only. No live order execution, no withdrawal permissions, no financial advice. Cryptocurrency trading involves substantial risk of loss. This is a paper-only information and signal system.

## Overview
Builds on previous versions (v11–v144) and the AI coding-agent harness from [zeekiankok92/aixtech-agent-harness-demo](https://github.com/zeekiankok92/aixtech-agent-harness-demo). Features:

- Asset-class specific strategies: Majors (BTC/ETH), Large Alts, DeFi tokens, Stablecoins, High-Volatility alts, Perpetual Futures
- Advanced multi-factor signals with additional CMO proxy for better momentum confirmation
- Adaptive sizing based on volatility targeting, regime, trend strength, anomalies, multi-horizon agreement, and asset class
- Advanced risk gates with anomaly veto
- Zero-trust security enhancements
- Synthetic data mode by default

## Quick Start
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
PYTHONPATH=src python -m crypto_trading demo
```

## Licence
MIT

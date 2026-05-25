# MiMo Crypto Signals

A trading signal generator that combines technical analysis with on-chain data, processed by MiMo LLM.

## Features
- Multi-timeframe technical analysis (1h, 4h, 1d)
- On-chain metrics integration (whale flows, DEX volume)
- MiMo-powered signal reasoning and confidence scoring
- Bitget futures integration for signal execution
- Telegram alert delivery

## Signal Flow
```
Market Data API → Technical Indicators → MiMo Analysis → Signal Output
On-Chain Data ──↗                                    ↓
                                          Confidence Score + Entry/SL/TP
```

## Supported Exchanges
- Bitget (primary)
- Binance (data only)

## Disclaimer
Educational purposes only. Not financial advice.

## License
MIT

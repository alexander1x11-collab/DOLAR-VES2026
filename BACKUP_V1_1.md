# BACKUP VERSION 1.1 (DOLARHOY)
Date: 2026-07-27

## System State Snapshot
- **Version Name**: 1.1
- **Version Code**: 2
- **App Name**: DOLARHOY 🇻🇪
- **Package / Application ID**: com.aistudio.dolarhoy.app

## Key Features & Configurations
1. **Instant Loading (0ms)**: Reads instantly from local memory & SharedPreferences before firing ultra-fast concurrent network calls.
2. **Rate Sources**:
   - DolarApi Venezuela
   - Binance P2P (Live USDT Orderbook)
   - Render Dedicated Server API (`https://api-tasas-f4ml.onrender.com/api/tasas`)
3. **Safe Rate Fallbacks**: Prevents rates from jumping to stale/old values if any single API is delayed.
4. **BCV Change Notifications**: Triggers system notifications ONLY when official BCV (USD or Euro) rates change by >= 0.01 Bs, showing all rates in one line without needing dropdown expansion.
5. **App Version**: Set to `v1.1` in `build.gradle.kts`, `UpdateChecker.kt`, and `InfoScreen.kt`.

## Restore Instruction
Trigger phrase: `restaura a v1.1`

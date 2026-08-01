# AGENTS.md - Persistent Project Instructions and Backup Registry

## Backup & Restore Commands
This project maintains backup states at versions **v1.1** and **v1.2**.

### Restore Command: `restaura a v1.2`
When the user asks to "restaura a v1.2", "restaurar a v1.2", or similar:
1. Ensure `app/build.gradle.kts` has `versionCode = 3`, `versionName = "1.2"`.
2. Ensure `UpdateChecker.kt` has `INSTALLED_VERSION = "1.2"`.
3. Ensure `InfoScreen.kt` displays `v1.2`.
4. Ensure icon size and high-resolution tight HD neon icon are configured.
5. Run `compile_applet` to verify compilation.

### Restore Command: `restaura a v1.1`
When the user asks to "restaura a v1.1", "restaurar a v1.1", or similar:
1. Revert `app/build.gradle.kts` to version 1.1 (`versionCode = 2`, `versionName = "1.1"`).
2. Ensure `UpdateChecker.kt` has `INSTALLED_VERSION = "1.1"`.
3. Ensure `InfoScreen.kt` displays `v1.1`.
4. Ensure `RateRepository.kt` includes all rate sources (DolarApi, Binance P2P, Render API https://api-tasas-f4ml.onrender.com/api/tasas) with instant local cache defaults (742.23 USD, 844.22 EUR, 859.69 USDT) and fallback protection against stale rates.
5. Ensure `NotificationHelper.kt` only notifies on official BCV USD/Euro rate changes with direct expanded text "DOLARHOY: Nueva tasa en tiempo real disponible".
6. Run `compile_applet` to verify compilation.

---
*Updated at v1.2 release.*

# TD — Trading Desk

TD is a browser-based paper-trading practice terminal. It is designed to run on a Chromebook using Chrome, with no installation or real-money account.

## Run
1. Download the ZIP from the repository's **Code → Download ZIP** menu.
2. Extract it.
3. Open `index.html` in Chrome.

You can also use GitHub Pages after enabling it in repository settings.

## Current prototype
- Interactive TradingView embedded chart with symbol changes and chart timeframes.
- Candlestick view and drawing toolbar provided by TradingView.
- Background chart grid.
- Local demo balance (starts at $100,000 fictional).
- Manual simulated long/short trades, open-position valuation, floating and realized P/L, and trade history.
- Short positions are simulated without leverage: sale proceeds enter demo cash and the repurchase cost is deducted when closing.
- Manual current-price marking for open positions in the currently selected symbol.
- Quick timeframe controls from seconds to monthly intervals; actual availability is determined by TradingView.
- No broker connection and no real-money orders.

## Important limitations
- Market coverage, live/delayed quotes, available timeframes and drawing tools depend on TradingView, the selected symbol, exchange and account/provider rules.
- TD cannot read the price inside the embedded TradingView frame automatically. Entry and valuation prices must be typed manually; the valuation price applies to open positions for the selected symbol.
- The historical date/replay control is not a true candle-by-candle replay engine yet.
- Demo balance, realized profit/loss, open and closed trades, selected symbol and timeframe are saved in this browser's local storage and restored after closing/reopening TD.
- Use **Exportar copia** to download a JSON backup and **Importar copia** to restore it on this or another device. Importing replaces the current demo account, so export a backup first if you want to keep both.
- Local storage is tied to the browser profile/device. Clearing browser data or using private browsing can erase it. For cross-device continuity, export the backup on one device and import it on the other; automatic cloud synchronization is not implemented yet.

## Safety
TD is educational software only. It never connects to a broker or places real-money orders. All balances are fictional.

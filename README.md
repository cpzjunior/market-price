| 🇺🇸 [en](README.md) | 🇧🇷 [pt-BR](README.pt-BR.md) |
|---|---|

# Market Price

A compact market watchlist and currency calculator in a single web page. No account, no API key, nothing to install.

**Open it: <https://cpzjunior.github.io/market-price/>**

Available in English (default), Spanish and Portuguese.

> [!NOTE]
> For personal use only. Prices may be delayed or wrong. See the [Disclaimer](#disclaimer).

## Use

- **Market** shows your list: currencies, crypto, B3 stocks, funds and indexes, and US stocks.
- **Calculator** converts currencies and crypto, always showing where the rate comes from. For stocks, type the price you see on the list. Choose buy or sell and, if there is one, type the brokerage fee in %: it is added to a purchase and subtracted from a sale.
- **Edit** changes the list, the language and the theme. Type a code or a name, such as `petr4` or `apple`, and pick a suggestion. A code that is not suggested also works.

You can also paste the code of a TradingView widget, or the link of another list, to import its symbols.

### Your list in a link

The address holds the list, so it can be saved as a bookmark or shared:

```
https://cpzjunior.github.io/market-price/?s=btcusd,usdbrl,ibov,bpac11
```

| Kind | Write | Examples |
|---|---|---|
| Currencies and crypto | both codes together | `usdbrl`, `btcusd`, `ethbrl` |
| B3 | the code | `petr4`, `bova11`, `ibov` |
| Anything else | `EXCHANGE:CODE`, as on TradingView | `NYSE:IBM` |

Add `&t=light` for the light theme. The browser also remembers your list, theme and language. A shared link carries the list and the theme, not the language.

### As an app or a floating window

Home screen and desktop widgets cannot show web pages, so the page does not become a real widget. The closest option on each system:

| System | How to install | Keep it above other windows |
|---|---|---|
| Windows 10 and 11 | In Edge or Chrome, install the page as an app | [PowerToys](https://learn.microsoft.com/windows/powertoys/always-on-top), with `Win + Ctrl + T` |
| Linux | In Chrome or Chromium, install the page as an app | On most desktops, right-click the title bar and choose to keep the window on top |
| macOS 14 or later | In Safari, **File > Add to Dock**; or install it with Chrome | Not available in the system |
| Android | In Chrome, open the menu and add the page to the home screen | Does not apply |
| iPhone and iPad | In Safari, **Share > Add to Home Screen** | Does not apply |

In Chrome on a computer, the option is under **More > Cast, save, and share > Install page as app**.

The installed app may start with the default list. If so, open **Edit > Import from TradingView** and paste the link of your list.

## Data sources

| Where | Source | How fresh |
|---|---|---|
| Market | [TradingView widget](https://www.tradingview.com/widget/) | Real time for currencies and crypto. Exchanges are delayed, marked with an orange **D**. |
| Calculator, currencies | [AwesomeAPI](https://docs.awesomeapi.com.br/api-de-moedas) | May be hours old. The page shows the time and highlights old rates. |
| Calculator, crypto | [Coinbase](https://docs.cdp.coinbase.com/coinbase-app/track-apis/exchange-rates) | Current |

The two tabs use different sources, so their values may differ slightly. The page cannot read the prices inside the TradingView widget.

## Privacy

There is no server, analytics or cookie of this project. The list and your options stay in the address and in your browser. The sources above receive the requests that your browser makes to them, and the page is hosted by GitHub.

## Development

Everything is in [`index.html`](index.html), without dependencies or a build step. Open the file in a browser to test it.

To add a language, copy one of the blocks in `TEXTS`, translate it, and add it to the language menu, to `locale()` and to the TradingView address.

## Contributing

Contributions are welcome! To report bugs, suggest features or ask questions, open an issue. See [CONTRIBUTING.md](CONTRIBUTING.md) for details.

## Disclaimer

- This is a personal project, provided "as is", without warranty. It is not investment advice.
- It is not affiliated with or endorsed by TradingView, Coinbase, AwesomeAPI or B3. Names and trademarks belong to their owners.
- The MIT License covers the code, not the market data or the TradingView widget, which follow the [terms](https://www.tradingview.com/policies/) of their owners. Keep the TradingView attribution if you reuse the page.

## License

[MIT](LICENSE)

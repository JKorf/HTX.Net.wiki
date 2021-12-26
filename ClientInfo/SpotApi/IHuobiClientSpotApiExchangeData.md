### IHuobiClientSpotApiExchangeData
`HuobiClient > SpotApi > ExchangeData`  
*[generated documentation]*  
*Huobi exchange data endpoints. Exchange data includes market data (tickers, order books, etc) and system status.*
  

***

<details>
<summary>
<b>GetAssetDetailsAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#apiv2-currency-amp-chains](https://huobiapi.github.io/docs/spot/v1/en/#apiv2-currency-amp-chains)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<HuobiAssetInfo>>> GetAssetDetailsAsync([Optional] string? asset, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|Filter by asset|
|`ct`|Cancellation token|

*Gets a list of supported currencies and chains*  

</p>
</details>

***

<details>
<summary>
<b>GetAssetsAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#get-all-supported-currencies](https://huobiapi.github.io/docs/spot/v1/en/#get-all-supported-currencies)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<string>>> GetAssetsAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Gets a list of supported currencies*  

</p>
</details>

***

<details>
<summary>
<b>GetKlinesAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#get-klines-candles](https://huobiapi.github.io/docs/spot/v1/en/#get-klines-candles)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<HuobiKline>>> GetKlinesAsync(string symbol, KlineInterval period, [Optional] int? limit, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get the data for|
|`period`|The period of a single candlestick|
|`limit`|The amount of candlesticks|
|`ct`|Cancellation token|

*Get candlestick data for a symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetLastTradeAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#get-the-last-trade](https://huobiapi.github.io/docs/spot/v1/en/#get-the-last-trade)  
</summary>
<p>

```C#  
Task<WebCallResult<HuobiSymbolTrade>> GetLastTradeAsync(string symbol, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to request for|
|`ct`|Cancellation token|

*Gets the last trade for a symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetNavAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#get-real-time-nav](https://huobiapi.github.io/docs/spot/v1/en/#get-real-time-nav)  
</summary>
<p>

```C#  
Task<WebCallResult<HuobiNav>> GetNavAsync(string symbol, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get the data for|
|`ct`|Cancellation token|

*Gets real time NAV for ETP*  

</p>
</details>

***

<details>
<summary>
<b>GetOrderBookAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#get-market-depth](https://huobiapi.github.io/docs/spot/v1/en/#get-market-depth)  
</summary>
<p>

```C#  
Task<WebCallResult<HuobiOrderBook>> GetOrderBookAsync(string symbol, int mergeStep, [Optional] int? limit, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to request for|
|`mergeStep`|The way the results will be merged together|
|`limit`|The depth of the book|
|`ct`|Cancellation token|

*Gets the order book for a symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetServerTimeAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#get-current-timestamp](https://huobiapi.github.io/docs/spot/v1/en/#get-current-timestamp)  
</summary>
<p>

```C#  
Task<WebCallResult<DateTime>> GetServerTimeAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Gets the server time*  

</p>
</details>

***

<details>
<summary>
<b>GetSymbolDetails24HAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#get-the-last-24h-market-summary](https://huobiapi.github.io/docs/spot/v1/en/#get-the-last-24h-market-summary)  
</summary>
<p>

```C#  
Task<WebCallResult<HuobiSymbolDetails>> GetSymbolDetails24HAsync(string symbol, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get the data for|
|`ct`|Cancellation token|

*Gets 24h stats for a symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetSymbolsAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#get-all-supported-trading-symbol](https://huobiapi.github.io/docs/spot/v1/en/#get-all-supported-trading-symbol)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<HuobiSymbol>>> GetSymbolsAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Gets a list of supported symbols*  

</p>
</details>

***

<details>
<summary>
<b>GetSymbolStatusAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#get-market-status](https://huobiapi.github.io/docs/spot/v1/en/#get-market-status)  
</summary>
<p>

```C#  
Task<WebCallResult<HuobiSymbolStatus>> GetSymbolStatusAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Gets the current market status*  

</p>
</details>

***

<details>
<summary>
<b>GetTickerAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#get-latest-aggregated-ticker](https://huobiapi.github.io/docs/spot/v1/en/#get-latest-aggregated-ticker)  
</summary>
<p>

```C#  
Task<WebCallResult<HuobiSymbolTickMerged>> GetTickerAsync(string symbol, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get the ticker for|
|`ct`|Cancellation token|

*Gets the ticker, including the best bid / best ask for a symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetTickersAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#get-latest-tickers-for-all-pairs](https://huobiapi.github.io/docs/spot/v1/en/#get-latest-tickers-for-all-pairs)  
</summary>
<p>

```C#  
Task<WebCallResult<HuobiSymbolTicks>> GetTickersAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Gets the latest ticker for all symbols*  

</p>
</details>

***

<details>
<summary>
<b>GetTradeHistoryAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#get-the-most-recent-trades](https://huobiapi.github.io/docs/spot/v1/en/#get-the-most-recent-trades)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<HuobiSymbolTrade>>> GetTradeHistoryAsync(string symbol, [Optional] int? limit, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get trades for|
|`limit`|The max number of results|
|`ct`|Cancellation token|

*Get the last x trades for a symbol*  

</p>
</details>

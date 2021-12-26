### IHuobiSocketClientSpotStreams
`HuobiClient > SpotApi > SpotStreams`  
*[generated documentation]*  
*Spot streams*
  

***

<details>
<summary>
<b>GetKlinesAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#get-latest-tickers-for-all-pairs](https://huobiapi.github.io/docs/spot/v1/en/#get-latest-tickers-for-all-pairs)  
</summary>
<p>

```C#  
Task<CallResult<IEnumerable<HuobiKline>>> GetKlinesAsync(string symbol, KlineInterval period);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get the data for|
|`period`|The period of a single candlestick|

*Gets candlestick data for a symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetOrderBookAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#market-by-price-incremental-update](https://huobiapi.github.io/docs/spot/v1/en/#market-by-price-incremental-update)  
</summary>
<p>

```C#  
Task<CallResult<HuobiIncementalOrderBook>> GetOrderBookAsync(string symbol, int levels);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get the data for|
|`levels`|The amount of rows. 5, 20, 150 or 400|

*Gets the current order book for a symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetOrderBookWithMergeStepAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#market-depth](https://huobiapi.github.io/docs/spot/v1/en/#market-depth)  
</summary>
<p>

```C#  
Task<CallResult<HuobiOrderBook>> GetOrderBookWithMergeStepAsync(string symbol, int mergeStep);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get the data for|
|`mergeStep`|The way the results will be merged together|

*Gets the current order book for a symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetSymbolDetailsAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#market-details](https://huobiapi.github.io/docs/spot/v1/en/#market-details)  
</summary>
<p>

```C#  
Task<CallResult<HuobiSymbolDetails>> GetSymbolDetailsAsync(string symbol);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get data for|

*Gets details for a symbol*  

</p>
</details>

***

<details>
<summary>
<b>GetTradeHistoryAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#trade-detail](https://huobiapi.github.io/docs/spot/v1/en/#trade-detail)  
</summary>
<p>

```C#  
Task<CallResult<IEnumerable<HuobiSymbolTradeDetails>>> GetTradeHistoryAsync(string symbol);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get trades for|

*Gets a list of trades for a symbol*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToAccountUpdatesAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#subscribe-account-change](https://huobiapi.github.io/docs/spot/v1/en/#subscribe-account-change)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToAccountUpdatesAsync(Action<DataEvent<HuobiAccountUpdate>> onAccountUpdate, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`onAccountUpdate`|Event handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to updates of account balances*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToBestOfferUpdatesAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#best-bid-offer](https://huobiapi.github.io/docs/spot/v1/en/#best-bid-offer)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToBestOfferUpdatesAsync(string symbol, Action<DataEvent<HuobiBestOffer>> onData, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Symbol to subscribe to|
|`onData`|Data handler|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to changes of a symbol's best ask/bid*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToKlineUpdatesAsync</b>  

</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToKlineUpdatesAsync(string symbol, KlineInterval period, Action<DataEvent<HuobiKline>> onData, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to subscribe to|
|`period`|The period of a single candlestick|
|`onData`|The handler for updates|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to candlestick updates for a symbol*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToOrderBookChangeUpdatesAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#market-by-price-incremental-update](https://huobiapi.github.io/docs/spot/v1/en/#market-by-price-incremental-update)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToOrderBookChangeUpdatesAsync(string symbol, int levels, Action<DataEvent<HuobiIncementalOrderBook>> onData, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to subscribe to|
|`levels`|The number of price levels. 5, 20, 150 or 400|
|`onData`|The handler for updates|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to order book updates for a symbol,*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToOrderDetailsUpdatesAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#subscribe-trade-details-amp-order-cancellation-post-clearing](https://huobiapi.github.io/docs/spot/v1/en/#subscribe-trade-details-amp-order-cancellation-post-clearing)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToOrderDetailsUpdatesAsync([Optional] string? symbol, [Optional] Action<DataEvent<HuobiTradeUpdate>>? onOrderMatch, [Optional] Action<DataEvent<HuobiOrderCancelationUpdate>>? onOrderCancel, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Subscribe to a specific symbol|
|`onOrderMatch`|Event handler for the order matched event|
|`onOrderCancel`|Event handler for the order canceled event|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to detailed order matched/canceled updates*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToOrderUpdatesAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#subscribe-order-updates](https://huobiapi.github.io/docs/spot/v1/en/#subscribe-order-updates)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToOrderUpdatesAsync([Optional] string? symbol, [Optional] Action<DataEvent<HuobiSubmittedOrderUpdate>>? onOrderSubmitted, [Optional] Action<DataEvent<HuobiMatchedOrderUpdate>>? onOrderMatched, [Optional] Action<DataEvent<HuobiCanceledOrderUpdate>>? onOrderCancelation, [Optional] Action<DataEvent<HuobiTriggerFailureOrderUpdate>>? onConditionalOrderTriggerFailure, [Optional] Action<DataEvent<HuobiOrderUpdate>>? onConditionalOrderCanceled, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|Subscribe on a specific symbol|
|`onOrderSubmitted`|Event handler for the order submitted event|
|`onOrderMatched`|Event handler for the order matched event|
|`onOrderCancelation`|Event handler for the order cancelled event|
|`onConditionalOrderTriggerFailure`|Event handler for the conditional order trigger failed event|
|`onConditionalOrderCanceled`|Event handler for the condition order canceled event|
|`ct`|Cancellation token for closing this subscription|

*Subscribe to updates of orders*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToPartialOrderBookUpdates100MilisecondAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#market-by-price-incremental-update](https://huobiapi.github.io/docs/spot/v1/en/#market-by-price-incremental-update)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToPartialOrderBookUpdates100MilisecondAsync(string symbol, int levels, Action<DataEvent<HuobiOrderBook>> onData, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to subscribe to|
|`levels`|The number of price levels. 5, 10 or 20|
|`onData`|The handler for updates|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to order book updates for a symbol*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToPartialOrderBookUpdates1SecondAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#market-depth](https://huobiapi.github.io/docs/spot/v1/en/#market-depth)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToPartialOrderBookUpdates1SecondAsync(string symbol, int mergeStep, Action<DataEvent<HuobiOrderBook>> onData, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to subscribe to|
|`mergeStep`|The way the results will be merged together|
|`onData`|The handler for updates|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to order book updates for a symbol*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToSymbolDetailUpdatesAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#market-details](https://huobiapi.github.io/docs/spot/v1/en/#market-details)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToSymbolDetailUpdatesAsync(string symbol, Action<DataEvent<HuobiSymbolDetails>> onData, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to subscribe to|
|`onData`|The handler for updates|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to symbol detail updates for a symbol*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToTickerUpdatesAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#market-ticker](https://huobiapi.github.io/docs/spot/v1/en/#market-ticker)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToTickerUpdatesAsync(string symbol, Action<DataEvent<HuobiSymbolTick>> onData, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to subscribe|
|`onData`|The handler for updates|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to updates for a symbol*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToTickerUpdatesAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#market-ticker](https://huobiapi.github.io/docs/spot/v1/en/#market-ticker)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToTickerUpdatesAsync(Action<DataEvent<HuobiSymbolDatas>> onData, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`onData`|The handler for updates|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to updates for all tickers*  

</p>
</details>

***

<details>
<summary>
<b>SubscribeToTradeUpdatesAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#trade-detail](https://huobiapi.github.io/docs/spot/v1/en/#trade-detail)  
</summary>
<p>

```C#  
Task<CallResult<UpdateSubscription>> SubscribeToTradeUpdatesAsync(string symbol, Action<DataEvent<HuobiSymbolTrade>> onData, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to subscribe to|
|`onData`|The handler for updates|
|`ct`|Cancellation token for closing this subscription|

*Subscribes to trade updates for a symbol*  

</p>
</details>

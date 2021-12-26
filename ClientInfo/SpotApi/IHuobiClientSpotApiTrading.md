### IHuobiClientSpotApiTrading
`HuobiClient > SpotApi > Trading`  
*[generated documentation]*  
*Huobi trading endpoints, placing and mananging orders.*
  

***

<details>
<summary>
<b>CancelOrderAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#submit-cancel-for-an-order](https://huobiapi.github.io/docs/spot/v1/en/#submit-cancel-for-an-order)  
</summary>
<p>

```C#  
Task<WebCallResult<long>> CancelOrderAsync(long orderId, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`orderId`|The id of the order to cancel|
|`ct`|Cancellation token|

*Cancels an open order*  

</p>
</details>

***

<details>
<summary>
<b>CancelOrderByClientOrderIdAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#submit-cancel-for-an-order-based-on-client-order-id](https://huobiapi.github.io/docs/spot/v1/en/#submit-cancel-for-an-order-based-on-client-order-id)  
</summary>
<p>

```C#  
Task<WebCallResult<long>> CancelOrderByClientOrderIdAsync(string clientOrderId, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`clientOrderId`|The client id of the order to cancel|
|`ct`|Cancellation token|

*Cancels an open order*  

</p>
</details>

***

<details>
<summary>
<b>CancelOrdersAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#submit-cancel-for-multiple-orders-by-ids](https://huobiapi.github.io/docs/spot/v1/en/#submit-cancel-for-multiple-orders-by-ids)  
</summary>
<p>

```C#  
Task<WebCallResult<HuobiBatchCancelResult>> CancelOrdersAsync([Optional] IEnumerable<long>? orderIds, [Optional] IEnumerable<string>? clientOrderIds, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`orderIds`|The ids of the orders to cancel|
|`clientOrderIds`|The client ids of the orders to cancel|
|`ct`|Cancellation token|

*Cancel multiple open orders*  

</p>
</details>

***

<details>
<summary>
<b>CancelOrdersByCriteriaAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#submit-cancel-for-multiple-orders-by-criteria](https://huobiapi.github.io/docs/spot/v1/en/#submit-cancel-for-multiple-orders-by-criteria)  
</summary>
<p>

```C#  
Task<WebCallResult<HuobiByCriteriaCancelResult>> CancelOrdersByCriteriaAsync([Optional] long? accountId, [Optional] IEnumerable<string>? symbols, [Optional] OrderSide? side, [Optional] int? limit, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`accountId`|The account id used for this cancel|
|`symbols`|The trading symbol list (maximum 10 symbols, default value all symbols)|
|`side`|Filter on the direction of the trade|
|`limit`|The number of orders to cancel [1, 100]|
|`ct`|Cancellation token|

*Cancel multiple open orders*  

</p>
</details>

***

<details>
<summary>
<b>GetClosedOrdersAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#search-past-orders](https://huobiapi.github.io/docs/spot/v1/en/#search-past-orders)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<HuobiOrder>>> GetClosedOrdersAsync(string symbol, [Optional] IEnumerable<OrderState>? states, [Optional] IEnumerable<OrderType>? types, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] long? fromId, [Optional] FilterDirection? direction, [Optional] int? limit, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get orders for|
|`states`|The states of orders to return|
|`types`|The types of orders to return|
|`startTime`|Only get orders after this date|
|`endTime`|Only get orders before this date|
|`fromId`|Only get orders with ID before or after this. Used together with the direction parameter|
|`direction`|Direction of the results to return when using the fromId parameter|
|`limit`|The max number of results|
|`ct`|Cancellation token|

*Gets a list of orders*  

</p>
</details>

***

<details>
<summary>
<b>GetHistoricalOrdersAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#search-historical-orders-within-48-hours](https://huobiapi.github.io/docs/spot/v1/en/#search-historical-orders-within-48-hours)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<HuobiOrder>>> GetHistoricalOrdersAsync([Optional] string? symbol, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] FilterDirection? direction, [Optional] int? limit, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`symbol`|The symbol to get orders for|
|`startTime`|Only get orders after this date|
|`endTime`|Only get orders before this date|
|`direction`|Direction of the results to return|
|`limit`|The max number of results|
|`ct`|Cancellation token|

*Gets a list of history orders*  

</p>
</details>

***

<details>
<summary>
<b>GetOpenOrdersAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#get-all-open-orders](https://huobiapi.github.io/docs/spot/v1/en/#get-all-open-orders)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<HuobiOpenOrder>>> GetOpenOrdersAsync([Optional] long? accountId, [Optional] string? symbol, [Optional] OrderSide? side, [Optional] int? limit, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`accountId`|The account id for which to get the orders for|
|`symbol`|The symbol for which to get the orders for|
|`side`|Only get buy or sell orders|
|`limit`|The max number of results|
|`ct`|Cancellation token|

*Gets a list of open orders*  

</p>
</details>

***

<details>
<summary>
<b>GetOrderAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#get-the-order-detail-of-an-order](https://huobiapi.github.io/docs/spot/v1/en/#get-the-order-detail-of-an-order)  
</summary>
<p>

```C#  
Task<WebCallResult<HuobiOrder>> GetOrderAsync(long orderId, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`orderId`|The id of the order to retrieve|
|`ct`|Cancellation token|

*Get details of an order*  

</p>
</details>

***

<details>
<summary>
<b>GetOrderByClientOrderIdAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#get-the-order-detail-of-an-order-based-on-client-order-id](https://huobiapi.github.io/docs/spot/v1/en/#get-the-order-detail-of-an-order-based-on-client-order-id)  
</summary>
<p>

```C#  
Task<WebCallResult<HuobiOrder>> GetOrderByClientOrderIdAsync(string clientOrderId, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`clientOrderId`|The client id of the order to retrieve|
|`ct`|Cancellation token|

*Get details of an order by client order id*  

</p>
</details>

***

<details>
<summary>
<b>GetOrderTradesAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#get-the-match-result-of-an-order](https://huobiapi.github.io/docs/spot/v1/en/#get-the-match-result-of-an-order)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<HuobiOrderTrade>>> GetOrderTradesAsync(long orderId, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`orderId`|The id of the order to get trades for|
|`ct`|Cancellation token|

*Gets a list of trades made for a specific order*  

</p>
</details>

***

<details>
<summary>
<b>GetUserTradesAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#search-match-results](https://huobiapi.github.io/docs/spot/v1/en/#search-match-results)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<HuobiOrderTrade>>> GetUserTradesAsync([Optional] IEnumerable<OrderState>? states, [Optional] string? symbol, [Optional] IEnumerable<OrderType>? types, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] long? fromId, [Optional] FilterDirection? direction, [Optional] int? limit, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`states`|Only return trades with specific states|
|`symbol`|The symbol to retrieve trades for|
|`types`|The type of orders to return|
|`startTime`|Only get orders after this date|
|`endTime`|Only get orders before this date|
|`fromId`|Only get orders with ID before or after this. Used together with the direction parameter|
|`direction`|Direction of the results to return when using the fromId parameter|
|`limit`|The max number of results|
|`ct`|Cancellation token|

*Gets a list of trades for a specific symbol*  

</p>
</details>

***

<details>
<summary>
<b>PlaceOrderAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#place-a-new-order](https://huobiapi.github.io/docs/spot/v1/en/#place-a-new-order)  
</summary>
<p>

```C#  
Task<WebCallResult<long>> PlaceOrderAsync(long accountId, string symbol, OrderSide side, OrderType type, decimal quantity, [Optional] decimal? price, [Optional] string? clientOrderId, [Optional] SourceType? source, [Optional] decimal? stopPrice, [Optional] Operator? stopOperator, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`accountId`|The account to place the order for|
|`symbol`|The symbol to place the order for|
|`side`|The side of the order|
|`type`|The type of the order|
|`quantity`|The quantity of the order|
|`price`|The price of the order. Should be omitted for market orders|
|`clientOrderId`|The clientOrderId the order should get|
|`source`|Source. defaults to SpotAPI|
|`stopPrice`|Stop price|
|`stopOperator`|Operator of the stop price|
|`ct`|Cancellation token|

*Places an order*  

</p>
</details>

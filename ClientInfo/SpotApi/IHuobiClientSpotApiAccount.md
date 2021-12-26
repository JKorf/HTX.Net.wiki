### IHuobiClientSpotApiAccount
`HuobiClient > SpotApi > Account`  
*[generated documentation]*  
*Huobi account endpoints. Account endpoints include balance info, withdraw/deposit info and requesting and account settings*
  

***

<details>
<summary>
<b>GetAccountHistoryAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#get-account-history](https://huobiapi.github.io/docs/spot/v1/en/#get-account-history)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<HuobiAccountHistory>>> GetAccountHistoryAsync(long accountId, [Optional] string? asset, [Optional] IEnumerable<TransactionType>? transactionTypes, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] SortingType? sort, [Optional] int? size, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`accountId`|The id of the account to get the balances for|
|`asset`|Asset name|
|`transactionTypes`|Blance change types|
|`startTime`|Far point of time of the query window. The maximum size of the query window is 1 hour. The query window can be shifted within 30 days|
|`endTime`|Near point of time of the query window. The maximum size of the query window is 1 hour. The query window can be shifted within 30 days|
|`sort`|Sorting order (Ascending by default)|
|`size`|Maximum number of items in each response (from 1 to 500, default is 100)|
|`ct`|Cancellation token|

*Gets a list of balance changes of specified user's account*  

</p>
</details>

***

<details>
<summary>
<b>GetAccountLedgerAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#get-account-ledger](https://huobiapi.github.io/docs/spot/v1/en/#get-account-ledger)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<HuobiLedgerEntry>>> GetAccountLedgerAsync(long accountId, [Optional] string? asset, [Optional] IEnumerable<TransactionType>? transactionTypes, [Optional] DateTime? startTime, [Optional] DateTime? endTime, [Optional] SortingType? sort, [Optional] int? size, [Optional] long? fromId, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`accountId`|The id of the account to get the ledger for|
|`asset`|Asset name|
|`transactionTypes`|Blanace change types|
|`startTime`|Far point of time of the query window. The maximum size of the query window is 10 days. The query window can be shifted within 30 days|
|`endTime`|Near point of time of the query window. The maximum size of the query window is 10 days. The query window can be shifted within 30 days|
|`sort`|Sorting order (Ascending by default)|
|`size`|Maximum number of items in each response (from 1 to 500, default is 100)|
|`fromId`|Only get orders with ID before or after this. Used together with the direction parameter|
|`ct`|Cancellation token|

*This endpoint returns the balance changes of specified user's account.*  

</p>
</details>

***

<details>
<summary>
<b>GetAccountsAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#get-all-accounts-of-the-current-user](https://huobiapi.github.io/docs/spot/v1/en/#get-all-accounts-of-the-current-user)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<HuobiAccount>>> GetAccountsAsync([Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`ct`|Cancellation token|

*Gets a list of accounts associated with the apikey/secret*  

</p>
</details>

***

<details>
<summary>
<b>GetAssetValuationAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#get-the-total-valuation-of-platform-assets](https://huobiapi.github.io/docs/spot/v1/en/#get-the-total-valuation-of-platform-assets)  
</summary>
<p>

```C#  
Task<WebCallResult<HuobiAccountValuation>> GetAssetValuationAsync(AccountType accountType, [Optional] string? valuationCurrency, [Optional] long? subUserId, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`accountType`|Type of account to valuate|
|`valuationCurrency`|The currency to get the value in|
|`subUserId`|The id of the sub user|
|`ct`|Cancellation token|

*Gets the valuation of all assets*  

</p>
</details>

***

<details>
<summary>
<b>GetBalancesAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#get-account-balance-of-a-specific-account](https://huobiapi.github.io/docs/spot/v1/en/#get-account-balance-of-a-specific-account)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<HuobiBalance>>> GetBalancesAsync(long accountId, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`accountId`|The id of the account to get the balances for|
|`ct`|Cancellation token|

*Gets a list of balances for a specific account*  

</p>
</details>

***

<details>
<summary>
<b>GetDepositAddressesAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#query-deposit-address](https://huobiapi.github.io/docs/spot/v1/en/#query-deposit-address)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<HuobiDepositAddress>>> GetDepositAddressesAsync(string asset, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`asset`|Asset|
|`ct`|Cancellation token|

*Parent user and sub user could query deposit address of corresponding chain, for a specific crypto currency (except IOTA).*  

</p>
</details>

***

<details>
<summary>
<b>GetSubAccountBalancesAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#get-account-balance-of-a-sub-user](https://huobiapi.github.io/docs/spot/v1/en/#get-account-balance-of-a-sub-user)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<HuobiBalance>>> GetSubAccountBalancesAsync(long subAccountId, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`subAccountId`|The id of the sub account to get the balances for|
|`ct`|Cancellation token|

*Gets a list of balances for a specific sub account*  

</p>
</details>

***

<details>
<summary>
<b>GetWithdrawDepositAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#search-for-existed-withdraws-and-deposits](https://huobiapi.github.io/docs/spot/v1/en/#search-for-existed-withdraws-and-deposits)  
</summary>
<p>

```C#  
Task<WebCallResult<IEnumerable<WithdrawDeposit>>> GetWithdrawDepositAsync(WithdrawDepositType type, [Optional] string? asset, [Optional] int? from, [Optional] int? size, [Optional] FilterDirection? direction, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`type`|Define transfer type to search|
|`asset`|The asset to withdraw|
|`from`|The transfer id to begin search|
|`size`|The number of items to return|
|`direction`|the order of response|
|`ct`||

*Parent user and sub user searche for all existed withdraws and deposits and return their latest status.*  

</p>
</details>

***

<details>
<summary>
<b>TransferAssetAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#asset-transfer](https://huobiapi.github.io/docs/spot/v1/en/#asset-transfer)  
</summary>
<p>

```C#  
Task<WebCallResult<HuobiTransactionResult>> TransferAssetAsync(long fromUserId, AccountType fromAccountType, long fromAccountId, long toUserId, AccountType toAccountType, long toAccountId, string asset, decimal quantity, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`fromUserId`|From user id|
|`fromAccountType`|From account type|
|`fromAccountId`|From account id|
|`toUserId`|To user id|
|`toAccountType`|To account type|
|`toAccountId`|To account id|
|`asset`|Asset to transfer|
|`quantity`|Amount to transfer|
|`ct`|Cancellation token|

*Transfer assets between accounts*  

</p>
</details>

***

<details>
<summary>
<b>TransferWithSubAccountAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#transfer-asset-between-parent-and-sub-account](https://huobiapi.github.io/docs/spot/v1/en/#transfer-asset-between-parent-and-sub-account)  
</summary>
<p>

```C#  
Task<WebCallResult<long>> TransferWithSubAccountAsync(long subAccountId, string asset, decimal quantity, TransferType transferType, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`subAccountId`|The target sub account id to transfer to or from|
|`asset`|The asset to transfer|
|`quantity`|The quantity of asset to transfer|
|`transferType`|The type of transfer|
|`ct`|Cancellation token|

*Transfer asset between parent and sub account*  

</p>
</details>

***

<details>
<summary>
<b>WithdrawAsync</b>  

[https://huobiapi.github.io/docs/spot/v1/en/#create-a-withdraw-request](https://huobiapi.github.io/docs/spot/v1/en/#create-a-withdraw-request)  
</summary>
<p>

```C#  
Task<WebCallResult<long>> WithdrawAsync(string address, string asset, decimal quantity, decimal fee, [Optional] string? network, [Optional] string? addressTag, [Optional] CancellationToken ct);  
```  

|Parameter|Description|
|---|---|
|`address`|The desination address of this withdraw|
|`asset`|Asset|
|`quantity`|The quantity of asset to withdraw|
|`fee`|The fee to pay with this withdraw|
|`network`|Set as "usdt" to withdraw USDT to OMNI, set as "trc20usdt" to withdraw USDT to TRX|
|`addressTag`|A tag specified for this address|
|`ct`||

*Parent user creates a withdraw request from spot account to an external address (exists in your withdraw address list), which doesn't require two-factor-authentication.*  

</p>
</details>

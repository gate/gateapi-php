# GateApi\CrossExApi

All URIs are relative to *https://api.gateio.ws/api/v4*

Method | HTTP request | Description
------------- | ------------- | -------------
[**listCrossexRuleSymbols**](CrossExApi.md#listCrossexRuleSymbols) | **GET** /crossex/rule/symbols | Query symbol information
[**listCrossexRuleOpenCapacity**](CrossExApi.md#listCrossexRuleOpenCapacity) | **GET** /crossex/rule/open_capacity | Query remaining platform opening capacity
[**listCrossexRuleRiskLimits**](CrossExApi.md#listCrossexRuleRiskLimits) | **GET** /crossex/rule/risk_limits | Query risk limit information
[**listCrossexTransferCoins**](CrossExApi.md#listCrossexTransferCoins) | **GET** /crossex/transfers/coin | Query supported transfer currencies
[**listCrossexTransfers**](CrossExApi.md#listCrossexTransfers) | **GET** /crossex/transfers | Query Fund Transfer History
[**createCrossexTransfer**](CrossExApi.md#createCrossexTransfer) | **POST** /crossex/transfers | Fund Transfer
[**createCrossexOrder**](CrossExApi.md#createCrossexOrder) | **POST** /crossex/orders | Create order
[**cancelBatchCrossexOrders**](CrossExApi.md#cancelBatchCrossexOrders) | **POST** /crossex/batch_cancel_orders | Batch cancel orders
[**getCrossexOrder**](CrossExApi.md#getCrossexOrder) | **GET** /crossex/orders/{order_id} | Query order details
[**updateCrossexOrder**](CrossExApi.md#updateCrossexOrder) | **PUT** /crossex/orders/{order_id} | Modify Order
[**cancelCrossexOrder**](CrossExApi.md#cancelCrossexOrder) | **DELETE** /crossex/orders/{order_id} | Cancel Order
[**createCrossexConvertQuote**](CrossExApi.md#createCrossexConvertQuote) | **POST** /crossex/convert/quote | Flash Swap Inquiry
[**createCrossexConvertOrder**](CrossExApi.md#createCrossexConvertOrder) | **POST** /crossex/convert/orders | Flash Swap Transaction
[**getCrossexAccount**](CrossExApi.md#getCrossexAccount) | **GET** /crossex/accounts | Query Account Assets
[**updateCrossexAccount**](CrossExApi.md#updateCrossexAccount) | **PUT** /crossex/accounts | Modify Account Contract Position Mode and Account Mode
[**getCrossexPositionsLeverage**](CrossExApi.md#getCrossexPositionsLeverage) | **GET** /crossex/positions/leverage | Query Contract Trading Pair Leverage Multiplier
[**updateCrossexPositionsLeverage**](CrossExApi.md#updateCrossexPositionsLeverage) | **POST** /crossex/positions/leverage | Modify Contract Trading Pair Leverage Multiplier
[**getCrossexMarginPositionsLeverage**](CrossExApi.md#getCrossexMarginPositionsLeverage) | **GET** /crossex/margin_positions/leverage | Query Leveraged Trading Pair Leverage Multiplier
[**updateCrossexMarginPositionsLeverage**](CrossExApi.md#updateCrossexMarginPositionsLeverage) | **POST** /crossex/margin_positions/leverage | Modify Leveraged Trading Pair Leverage Multiplier
[**closeCrossexPosition**](CrossExApi.md#closeCrossexPosition) | **POST** /crossex/position | Close a position in full.
[**getCrossexPositionsMarginMode**](CrossExApi.md#getCrossexPositionsMarginMode) | **GET** /crossex/positions/margin_mode | Get futures position margin mode
[**updateCrossexPositionsMarginMode**](CrossExApi.md#updateCrossexPositionsMarginMode) | **POST** /crossex/positions/margin_mode | Update futures position margin mode
[**updateCrossexPositionsMargin**](CrossExApi.md#updateCrossexPositionsMargin) | **POST** /crossex/positions/margin | Increase or decrease isolated margin
[**getCrossexInterestRate**](CrossExApi.md#getCrossexInterestRate) | **GET** /crossex/interest_rate | Query margin asset interest rates
[**getCrossexFee**](CrossExApi.md#getCrossexFee) | **GET** /crossex/fee | Query User Fee Rates
[**listCrossexPositions**](CrossExApi.md#listCrossexPositions) | **GET** /crossex/positions | Query Contract Positions
[**listCrossexSecurityPositions**](CrossExApi.md#listCrossexSecurityPositions) | **GET** /crossex/security_positions | List security positions
[**listCrossexMarginPositions**](CrossExApi.md#listCrossexMarginPositions) | **GET** /crossex/margin_positions | Query Leveraged Positions
[**listCrossexAdlRank**](CrossExApi.md#listCrossexAdlRank) | **GET** /crossex/adl_rank | Query ADL Position Reduction Ranking
[**listCrossexOpenOrders**](CrossExApi.md#listCrossexOpenOrders) | **GET** /crossex/open_orders | Query All Current Open Orders
[**listCrossexHistoryOrders**](CrossExApi.md#listCrossexHistoryOrders) | **GET** /crossex/history_orders | Query order history
[**listCrossexHistoryPositions**](CrossExApi.md#listCrossexHistoryPositions) | **GET** /crossex/history_positions | Query Contract Position History
[**listCrossexHistoryMarginPositions**](CrossExApi.md#listCrossexHistoryMarginPositions) | **GET** /crossex/history_margin_positions | Query Leveraged Position History
[**listCrossexHistoryMarginInterests**](CrossExApi.md#listCrossexHistoryMarginInterests) | **GET** /crossex/history_margin_interests | Query Leveraged Interest Deduction History
[**listCrossexHistoryTrades**](CrossExApi.md#listCrossexHistoryTrades) | **GET** /crossex/history_trades | Query filled history
[**listCrossexAccountBook**](CrossExApi.md#listCrossexAccountBook) | **GET** /crossex/account_book | Query Account Asset Change History
[**listCrossexCoinDiscountRate**](CrossExApi.md#listCrossexCoinDiscountRate) | **GET** /crossex/coin_discount_rate | Query Currency Discount Rate
[**listCrossexMarketTickers**](CrossExApi.md#listCrossexMarketTickers) | **GET** /crossex/market/tickers | Get exchange tickers
[**listCrossexMarketFundingInfo**](CrossExApi.md#listCrossexMarketFundingInfo) | **GET** /crossex/market/funding_info | Get exchange futures funding rate information


## listCrossexRuleSymbols

> \GateApi\Model\Symbol[] listCrossexRuleSymbols($symbols)

Query symbol information

Query trading symbols and their rules.  Stock and ETF symbols use `{market}_{business_type}_{security_code}_USDT`. Examples include `US_STOCK_AAPL_USDT`, `HK_STOCK_00700_USDT`, and `US_ETF_SPY_USDT`.  Aster futures symbols use `ASTER_FUTURE_{Base}_{Counter}`.  Hyperliquid HIP-3 (builder-deployed perpetual) symbols can include a DEX prefix. For example, the `xyz:` prefix is part of `HYPERLIQUID_FUTURE_xyz:XYZ100_USDC`. Use the full `symbol` returned by this endpoint for order placement, queries, and subscriptions.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


$apiInstance = new GateApi\Api\CrossExApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$associate_array['symbols'] = 'symbols_example'; // string | Comma-separated list of trading pairs Example: BINANCE_FUTURE_ADA_USDT,OKX_FUTURE_ADA_USDT,US_STOCK_AAPL_USDT

try {
    $result = $apiInstance->listCrossexRuleSymbols($associate_array);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExApi->listCrossexRuleSymbols: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

Note: the input parameter is an associative array with the keys listed as the parameter name below.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **symbols** | **string**| Comma-separated list of trading pairs Example: BINANCE_FUTURE_ADA_USDT,OKX_FUTURE_ADA_USDT,US_STOCK_AAPL_USDT | [optional]

### Return type

[**\GateApi\Model\Symbol[]**](../Model/Symbol.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## listCrossexRuleOpenCapacity

> \GateApi\Model\CrossexOpenCapacity[] listCrossexRuleOpenCapacity()

Query remaining platform opening capacity

Query the current maximum remaining opening notional value for each futures trading pair in the LONG and SHORT directions. Only trading pairs and position sides with remaining opening capacity below the threshold are returned; omission means the remaining capacity is at least the threshold. When `available_to_open_notional` is `0`, no position can currently be opened for that trading pair and position side. Closing positions is not affected by this rule.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


$apiInstance = new GateApi\Api\CrossExApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);

try {
    $result = $apiInstance->listCrossexRuleOpenCapacity();
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExApi->listCrossexRuleOpenCapacity: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\GateApi\Model\CrossexOpenCapacity[]**](../Model/CrossexOpenCapacity.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## listCrossexRuleRiskLimits

> \GateApi\Model\CrossexRiskLimit[] listCrossexRuleRiskLimits($symbols)

Query risk limit information

Query risk limit information for futures/margin trading pairs

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


$apiInstance = new GateApi\Api\CrossExApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$symbols = 'BINANCE_FUTURE_AAVE_USDT'; // string | Trading Pair List, multiple separated by commas Example values: BINANCE_FUTURE_ADA_USDT,GATE_MARGIN_ADA_USDT

try {
    $result = $apiInstance->listCrossexRuleRiskLimits($symbols);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExApi->listCrossexRuleRiskLimits: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **symbols** | **string**| Trading Pair List, multiple separated by commas Example values: BINANCE_FUTURE_ADA_USDT,GATE_MARGIN_ADA_USDT |

### Return type

[**\GateApi\Model\CrossexRiskLimit[]**](../Model/CrossexRiskLimit.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## listCrossexTransferCoins

> \GateApi\Model\CrossexTransferCoin[] listCrossexTransferCoins($coin)

Query supported transfer currencies

`est_fee`: Estimated fee. When a fund transfer involves an on-chain withdrawal, the exchange charges this fee. This value is for reference only; the actual fee charged by the exchange applies

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


$apiInstance = new GateApi\Api\CrossExApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$associate_array['coin'] = 'BTC'; // string | Query by specified currency name

try {
    $result = $apiInstance->listCrossexTransferCoins($associate_array);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExApi->listCrossexTransferCoins: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

Note: the input parameter is an associative array with the keys listed as the parameter name below.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **coin** | **string**| Query by specified currency name | [optional]

### Return type

[**\GateApi\Model\CrossexTransferCoin[]**](../Model/CrossexTransferCoin.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## listCrossexTransfers

> \GateApi\Model\CrossexTransferRecord[] listCrossexTransfers($coin, $status, $order_id, $from, $to, $page, $limit)

Query Fund Transfer History

Rate limit: 1,200 requests per 60 seconds.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$associate_array['coin'] = 'USDT, BTC, ETH'; // string | Query by specified currency name
$associate_array['status'] = 'status_example'; // string | Filter by transfer status
$associate_array['order_id'] = '38083797492939266'; // string | Supports querying by the order ID returned when creating an order (tx_id), as well as a user-defined custom ID specified at creation (text)
$associate_array['from'] = 1750681141933; // int | Start timestamp for the query
$associate_array['to'] = 1750681141933; // int | End timestamp for the query, defaults to current time if not specified
$associate_array['page'] = 1; // int | Page number
$associate_array['limit'] = 100; // int | Maximum number returned by list, max 1000

try {
    $result = $apiInstance->listCrossexTransfers($associate_array);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExApi->listCrossexTransfers: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

Note: the input parameter is an associative array with the keys listed as the parameter name below.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **coin** | **string**| Query by specified currency name | [optional]
 **status** | **string**| Filter by transfer status | [optional]
 **order_id** | **string**| Supports querying by the order ID returned when creating an order (tx_id), as well as a user-defined custom ID specified at creation (text) | [optional]
 **from** | **int**| Start timestamp for the query | [optional]
 **to** | **int**| End timestamp for the query, defaults to current time if not specified | [optional]
 **page** | **int**| Page number | [optional]
 **limit** | **int**| Maximum number returned by list, max 1000 | [optional]

### Return type

[**\GateApi\Model\CrossexTransferRecord[]**](../Model/CrossexTransferRecord.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## createCrossexTransfer

> \GateApi\Model\CrossexTransferResponse createCrossexTransfer($crossex_transfer_request)

Fund Transfer

Rate limit: 10 requests per 10 seconds.  - USDT in cross-exchange account mode (`CROSS_EXCHANGE`): one of `from` or `to` must be `SPOT`, and the other must be `CROSSEX`. The API treats a venue-specific account such as `CROSSEX_GATE` as `CROSSEX` in this mode. - USDT in exchange-specific account mode (`ISOLATED_EXCHANGE`): specify `CROSSEX_${exchange_type}` on one side and `SPOT` or a `CROSSEX_${exchange_type}` account on the other. If you specify `CROSSEX`, the API treats it as `CROSSEX_GATE`. - Currencies other than USDT: specify a venue-specific account (`CROSSEX_${exchange_type}`) for any CrossEx side. Transfers can also be made between venue-specific accounts, for example from `CROSSEX_BINANCE` to `CROSSEX_GATE`. - If either account is `CROSSEX_KRAKEN`, only USDT is supported. - If either account is `CROSSEX_DERIBIT`, only USDC is supported. - For `CROSSEX_HYPERLIQUID` or `CROSSEX_LIGHTER`, only USDC transfers to or from `SPOT` are supported. - For `CROSSEX_ASTER`, only USDT transfers to or from `SPOT` are supported. - The prediction market account (`CROSSEX_FUND`) supports only USDC transfers to and from the spot account (`SPOT`). To fund the prediction market account, set `from` to `SPOT` and `to` to `CROSSEX_FUND`. To transfer USDC back, reverse these values.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$crossex_transfer_request = new \GateApi\Model\CrossexTransferRequest(); // \GateApi\Model\CrossexTransferRequest | 

try {
    $result = $apiInstance->createCrossexTransfer($crossex_transfer_request);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExApi->createCrossexTransfer: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **crossex_transfer_request** | [**\GateApi\Model\CrossexTransferRequest**](../Model/CrossexTransferRequest.md)|  | [optional]

### Return type

[**\GateApi\Model\CrossexTransferResponse**](../Model/CrossexTransferResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## createCrossexOrder

> \GateApi\Model\CrossexOrderActionResponse createCrossexOrder($crossex_order_request)

Create order

Rate limit: 100 requests per 10 seconds. Each user can have at most 1,000 open orders.  Stock and ETF orders have an additional per-user limit of one request per second. Use cross-exchange account mode (`CROSS_EXCHANGE`), `GTC`, and `qty`. These orders do not support `quote_qty`. Prices use the listing market's quote currency (`USD` for US, `HKD` for Hong Kong, `KRW` for South Korea, and `JPY` for Japan).  For a stock or ETF buy order, CrossEx uses the order price and the current market exchange rate to calculate how much USDT to reserve for the purchase. The API returns `COMMON_FAIL_ORDER_ERROR` if the exchange rate is unavailable or if a market buy lacks the latest price it needs.  A stock or ETF order in exchange-specific account mode returns `SECURITY_ORDER_NOT_SUPPORT`. A stock or ETF order with a time-in-force other than `GTC` returns `SECURITY_ORDER_ONLY_SUPPORT_GTC`.  Hyperliquid, Lighter, and Aster futures do not support `FOK`.  Once a futures contract begins its position adjustment (rebase), order placement returns HTTP `422` with `label` set to `TRADE_REBASE_TASK_STARTED`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$crossex_order_request = new \GateApi\Model\CrossexOrderRequest(); // \GateApi\Model\CrossexOrderRequest | 

try {
    $result = $apiInstance->createCrossexOrder($crossex_order_request);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExApi->createCrossexOrder: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **crossex_order_request** | [**\GateApi\Model\CrossexOrderRequest**](../Model/CrossexOrderRequest.md)|  | [optional]

### Return type

[**\GateApi\Model\CrossexOrderActionResponse**](../Model/CrossexOrderActionResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## cancelBatchCrossexOrders

> \GateApi\Model\CrossexBatchCancelOrderResponse[] cancelBatchCrossexOrders($crossex_batch_cancel_order_request)

Batch cancel orders

Cancel multiple specified orders. Either order_id or text is required; if both are provided, order_id takes precedence. Rate limit: 100 requests per 10 seconds

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$crossex_batch_cancel_order_request = array(new \GateApi\Model\CrossexBatchCancelOrderRequest()); // \GateApi\Model\CrossexBatchCancelOrderRequest[] | 

try {
    $result = $apiInstance->cancelBatchCrossexOrders($crossex_batch_cancel_order_request);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExApi->cancelBatchCrossexOrders: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **crossex_batch_cancel_order_request** | [**\GateApi\Model\CrossexBatchCancelOrderRequest[]**](../Model/CrossexBatchCancelOrderRequest.md)|  |

### Return type

[**\GateApi\Model\CrossexBatchCancelOrderResponse[]**](../Model/CrossexBatchCancelOrderResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## getCrossexOrder

> \GateApi\Model\CrossexOrder getCrossexOrder($order_id)

Query order details

Rate Limit: 200 requests per 10 seconds

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$order_id = '2048522992198912'; // string | 1. Supports querying order IDs returned when creating orders 2. Supports custom IDs specified by users when creating orders (i.e., the text field)

try {
    $result = $apiInstance->getCrossexOrder($order_id);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExApi->getCrossexOrder: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **string**| 1. Supports querying order IDs returned when creating orders 2. Supports custom IDs specified by users when creating orders (i.e., the text field) |

### Return type

[**\GateApi\Model\CrossexOrder**](../Model/CrossexOrder.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## updateCrossexOrder

> \GateApi\Model\CrossexOrderActionResponse updateCrossexOrder($order_id, $crossex_order_update_request)

Modify Order

Rate limit: 100 requests per 10 seconds.  You can amend the quantity, the price, or both. Provide at least one new positive value. Omit `qty` or `price`, or send `\"0\"` for that field, to keep its current value.  Once the contract begins its position adjustment (rebase), this endpoint returns HTTP `422` with `label` set to `TRADE_REBASE_TASK_STARTED`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$order_id = 'order_id_example'; // string | Support Order ID or Text for Modify Order
$crossex_order_update_request = new \GateApi\Model\CrossexOrderUpdateRequest(); // \GateApi\Model\CrossexOrderUpdateRequest | 

try {
    $result = $apiInstance->updateCrossexOrder($order_id, $crossex_order_update_request);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExApi->updateCrossexOrder: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **string**| Support Order ID or Text for Modify Order |
 **crossex_order_update_request** | [**\GateApi\Model\CrossexOrderUpdateRequest**](../Model/CrossexOrderUpdateRequest.md)|  | [optional]

### Return type

[**\GateApi\Model\CrossexOrderActionResponse**](../Model/CrossexOrderActionResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## cancelCrossexOrder

> \GateApi\Model\CrossexOrderActionResponse cancelCrossexOrder($order_id)

Cancel Order

Rate Limit: 100 requests per 10 seconds

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$order_id = 'order_id_example'; // string | Support Order ID or Text for Cancel Order

try {
    $result = $apiInstance->cancelCrossexOrder($order_id);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExApi->cancelCrossexOrder: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **string**| Support Order ID or Text for Cancel Order |

### Return type

[**\GateApi\Model\CrossexOrderActionResponse**](../Model/CrossexOrderActionResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## createCrossexConvertQuote

> \GateApi\Model\CrossexConvertQuoteResponse createCrossexConvertQuote($crossex_convert_quote_request)

Flash Swap Inquiry

Rate limit: 100 requests per day For HYPERLIQUID, swaps between `HYPERLIQUID_USDC` and `CROSSEX_USDT` are supported. Flash Swap in isolated exchange mode is not currently supported for HYPERLIQUID. For LIGHTER, swaps between `LIGHTER_USDC` and `CROSSEX_USDT` are supported. Flash Swap in isolated exchange mode is not currently supported for LIGHTER. For KRAKEN, only conversion from `KRAKEN_USD` to `CROSSEX_USDT` is supported. Flash Swap in isolated exchange mode is not currently supported for KRAKEN.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$crossex_convert_quote_request = new \GateApi\Model\CrossexConvertQuoteRequest(); // \GateApi\Model\CrossexConvertQuoteRequest | 

try {
    $result = $apiInstance->createCrossexConvertQuote($crossex_convert_quote_request);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExApi->createCrossexConvertQuote: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **crossex_convert_quote_request** | [**\GateApi\Model\CrossexConvertQuoteRequest**](../Model/CrossexConvertQuoteRequest.md)|  | [optional]

### Return type

[**\GateApi\Model\CrossexConvertQuoteResponse**](../Model/CrossexConvertQuoteResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## createCrossexConvertOrder

> \GateApi\Model\CrossexConvertOrderResponse createCrossexConvertOrder($crossex_convert_order_request)

Flash Swap Transaction

Rate limit: 10 requests per 10 seconds

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$crossex_convert_order_request = new \GateApi\Model\CrossexConvertOrderRequest(); // \GateApi\Model\CrossexConvertOrderRequest | 

try {
    $result = $apiInstance->createCrossexConvertOrder($crossex_convert_order_request);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExApi->createCrossexConvertOrder: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **crossex_convert_order_request** | [**\GateApi\Model\CrossexConvertOrderRequest**](../Model/CrossexConvertOrderRequest.md)|  | [optional]

### Return type

[**\GateApi\Model\CrossexConvertOrderResponse**](../Model/CrossexConvertOrderResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## getCrossexAccount

> \GateApi\Model\CrossexAccount getCrossexAccount($exchange_type)

Query Account Assets

Rate limit: 200 requests per 10 seconds If 100% <= initial_margin_rate < 110%, transferring out the margin currency is prohibited. If initial_margin_rate < 100%, the system automatically cancels orders; only closing positions is allowed, not opening new ones. If maintenance_margin_rate <= 100%, the system forces liquidation.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$associate_array['exchange_type'] = 'ASTER'; // string | Trading venue identifier. Omit this parameter in cross-exchange account mode (`CROSS_EXCHANGE`). In exchange-specific account mode (`ISOLATED_EXCHANGE`), specify one of `BINANCE`, `OKX`, `GATE`, `BYBIT`, `KRAKEN`, `HYPERLIQUID`, `DERIBIT`, `LIGHTER`, or `ASTER`.

try {
    $result = $apiInstance->getCrossexAccount($associate_array);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExApi->getCrossexAccount: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

Note: the input parameter is an associative array with the keys listed as the parameter name below.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **exchange_type** | **string**| Trading venue identifier. Omit this parameter in cross-exchange account mode (&#x60;CROSS_EXCHANGE&#x60;). In exchange-specific account mode (&#x60;ISOLATED_EXCHANGE&#x60;), specify one of &#x60;BINANCE&#x60;, &#x60;OKX&#x60;, &#x60;GATE&#x60;, &#x60;BYBIT&#x60;, &#x60;KRAKEN&#x60;, &#x60;HYPERLIQUID&#x60;, &#x60;DERIBIT&#x60;, &#x60;LIGHTER&#x60;, or &#x60;ASTER&#x60;. | [optional]

### Return type

[**\GateApi\Model\CrossexAccount**](../Model/CrossexAccount.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## updateCrossexAccount

> \GateApi\Model\CrossexAccountUpdateResponse updateCrossexAccount($crossex_account_update_request)

Modify Account Contract Position Mode and Account Mode

Rate Limit: 100 requests per 60 seconds. position_mode+exchange_type modifies contract position mode (exchange_type is required when the user's account mode is split exchange); account_mode modifies the user's account mode.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$crossex_account_update_request = new \GateApi\Model\CrossexAccountUpdateRequest(); // \GateApi\Model\CrossexAccountUpdateRequest | 

try {
    $result = $apiInstance->updateCrossexAccount($crossex_account_update_request);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExApi->updateCrossexAccount: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **crossex_account_update_request** | [**\GateApi\Model\CrossexAccountUpdateRequest**](../Model/CrossexAccountUpdateRequest.md)|  | [optional]

### Return type

[**\GateApi\Model\CrossexAccountUpdateResponse**](../Model/CrossexAccountUpdateResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## getCrossexPositionsLeverage

> map[string,string] getCrossexPositionsLeverage($symbols)

Query Contract Trading Pair Leverage Multiplier

Rate Limit: 200 requests per 10 seconds

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$associate_array['symbols'] = 'BINANCE_FUTURE_BTC_USDT,OKX_FUTURE_BTC_USDT,GATE_FUTURE_BTC_USDT'; // string | Trading Pair List, multiple separated by commas

try {
    $result = $apiInstance->getCrossexPositionsLeverage($associate_array);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExApi->getCrossexPositionsLeverage: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

Note: the input parameter is an associative array with the keys listed as the parameter name below.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **symbols** | **string**| Trading Pair List, multiple separated by commas | [optional]

### Return type

**map[string,string]**

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## updateCrossexPositionsLeverage

> \GateApi\Model\CrossexLeverageResponse updateCrossexPositionsLeverage($crossex_leverage_request)

Modify Contract Trading Pair Leverage Multiplier

Rate limit: 100 requests per 10 seconds.  Once the contract begins its position adjustment (rebase), a request to change leverage returns HTTP `422` with `label` set to `TRADE_REBASE_TASK_STARTED`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$crossex_leverage_request = new \GateApi\Model\CrossexLeverageRequest(); // \GateApi\Model\CrossexLeverageRequest | 

try {
    $result = $apiInstance->updateCrossexPositionsLeverage($crossex_leverage_request);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExApi->updateCrossexPositionsLeverage: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **crossex_leverage_request** | [**\GateApi\Model\CrossexLeverageRequest**](../Model/CrossexLeverageRequest.md)|  | [optional]

### Return type

[**\GateApi\Model\CrossexLeverageResponse**](../Model/CrossexLeverageResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## getCrossexMarginPositionsLeverage

> map[string,string] getCrossexMarginPositionsLeverage($symbols)

Query Leveraged Trading Pair Leverage Multiplier

Rate Limit: 200 requests per 10 seconds

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$associate_array['symbols'] = 'BINANCE_MARGIN_BTC_USDT,OKX_MARGIN_BTC_USDT,GATE_MARGIN_BTC_USDT'; // string | Trading Pair List, multiple separated by commas

try {
    $result = $apiInstance->getCrossexMarginPositionsLeverage($associate_array);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExApi->getCrossexMarginPositionsLeverage: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

Note: the input parameter is an associative array with the keys listed as the parameter name below.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **symbols** | **string**| Trading Pair List, multiple separated by commas | [optional]

### Return type

**map[string,string]**

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## updateCrossexMarginPositionsLeverage

> \GateApi\Model\CrossexLeverageResponse updateCrossexMarginPositionsLeverage($crossex_leverage_request)

Modify Leveraged Trading Pair Leverage Multiplier

Rate Limit: 100 requests per 10 seconds

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$crossex_leverage_request = new \GateApi\Model\CrossexLeverageRequest(); // \GateApi\Model\CrossexLeverageRequest | 

try {
    $result = $apiInstance->updateCrossexMarginPositionsLeverage($crossex_leverage_request);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExApi->updateCrossexMarginPositionsLeverage: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **crossex_leverage_request** | [**\GateApi\Model\CrossexLeverageRequest**](../Model/CrossexLeverageRequest.md)|  | [optional]

### Return type

[**\GateApi\Model\CrossexLeverageResponse**](../Model/CrossexLeverageResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## closeCrossexPosition

> \GateApi\Model\CrossexOrderActionResponse closeCrossexPosition($crossex_close_position_request)

Close a position in full.

Rate limit: 100 requests per day. This endpoint fully closes small futures (`FUTURE`) or margin (`MARGIN`) positions.  The account must have no open orders for the `symbol`. If the position's notional value is below `minNotional` or its size is below `minSize`, the system submits an order to close the entire position immediately. This handles positions that are too small to close through a regular order on the venue.  Once the contract begins its position adjustment (rebase), this endpoint returns HTTP `422` with `label` set to `TRADE_REBASE_TASK_STARTED`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$crossex_close_position_request = new \GateApi\Model\CrossexClosePositionRequest(); // \GateApi\Model\CrossexClosePositionRequest | 

try {
    $result = $apiInstance->closeCrossexPosition($crossex_close_position_request);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExApi->closeCrossexPosition: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **crossex_close_position_request** | [**\GateApi\Model\CrossexClosePositionRequest**](../Model/CrossexClosePositionRequest.md)|  | [optional]

### Return type

[**\GateApi\Model\CrossexOrderActionResponse**](../Model/CrossexOrderActionResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## getCrossexPositionsMarginMode

> \GateApi\Model\CrossexMarginModeResponse getCrossexPositionsMarginMode($symbol)

Get futures position margin mode

Rate Limit: 200 requests per 10 seconds

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$symbol = 'HYPERLIQUID_FUTURE_CXMT_USDC'; // string | Futures trading pair

try {
    $result = $apiInstance->getCrossexPositionsMarginMode($symbol);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExApi->getCrossexPositionsMarginMode: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **symbol** | **string**| Futures trading pair |

### Return type

[**\GateApi\Model\CrossexMarginModeResponse**](../Model/CrossexMarginModeResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## updateCrossexPositionsMarginMode

> \GateApi\Model\CrossexMarginModeResponse updateCrossexPositionsMarginMode($crossex_margin_mode_request)

Update futures position margin mode

Rate limit: 100 requests per 10 seconds. Only Hyperliquid futures trading pairs are supported. The margin mode cannot be changed while open orders or positions exist

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$crossex_margin_mode_request = new \GateApi\Model\CrossexMarginModeRequest(); // \GateApi\Model\CrossexMarginModeRequest | 

try {
    $result = $apiInstance->updateCrossexPositionsMarginMode($crossex_margin_mode_request);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExApi->updateCrossexPositionsMarginMode: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **crossex_margin_mode_request** | [**\GateApi\Model\CrossexMarginModeRequest**](../Model/CrossexMarginModeRequest.md)|  | [optional]

### Return type

[**\GateApi\Model\CrossexMarginModeResponse**](../Model/CrossexMarginModeResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## updateCrossexPositionsMargin

> \GateApi\Model\CrossexIsolatedMarginResponse updateCrossexPositionsMargin($crossex_isolated_margin_request)

Increase or decrease isolated margin

Rate limit: 100 requests per 10 seconds. This endpoint adjusts isolated margin on Hyperliquid futures positions only.  Once the contract begins its position adjustment (rebase), this endpoint returns HTTP `422` with `label` set to `TRADE_REBASE_TASK_STARTED`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$crossex_isolated_margin_request = new \GateApi\Model\CrossexIsolatedMarginRequest(); // \GateApi\Model\CrossexIsolatedMarginRequest | 

try {
    $result = $apiInstance->updateCrossexPositionsMargin($crossex_isolated_margin_request);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExApi->updateCrossexPositionsMargin: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **crossex_isolated_margin_request** | [**\GateApi\Model\CrossexIsolatedMarginRequest**](../Model/CrossexIsolatedMarginRequest.md)|  | [optional]

### Return type

[**\GateApi\Model\CrossexIsolatedMarginResponse**](../Model/CrossexIsolatedMarginResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## getCrossexInterestRate

> \GateApi\Model\CrossexInterestRate[] getCrossexInterestRate($coin, $exchange_type)

Query margin asset interest rates

Rate Limit: 200 requests per 10 seconds

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$associate_array['coin'] = 'SOL'; // string | Query by specified currency name
$associate_array['exchange_type'] = 'BINANCE,OKX,GATE,BYBIT,KRAKEN,HYPERLIQUID,DERIBIT,LIGHTER'; // string | Exchange

try {
    $result = $apiInstance->getCrossexInterestRate($associate_array);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExApi->getCrossexInterestRate: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

Note: the input parameter is an associative array with the keys listed as the parameter name below.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **coin** | **string**| Query by specified currency name | [optional]
 **exchange_type** | **string**| Exchange | [optional]

### Return type

[**\GateApi\Model\CrossexInterestRate[]**](../Model/CrossexInterestRate.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## getCrossexFee

> \GateApi\Model\InlineResponse200[] getCrossexFee()

Query User Fee Rates

Rate Limit: 200 requests per 10 seconds

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getCrossexFee();
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExApi->getCrossexFee: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\GateApi\Model\InlineResponse200[]**](../Model/InlineResponse200.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## listCrossexPositions

> \GateApi\Model\CrossexPosition[] listCrossexPositions($symbol, $exchange_type)

Query Contract Positions

Rate limit: 200 requests per 10 seconds.  While the contract's position adjustment (rebase) is in progress, recalculation of mark price, position value, and unrealized PnL is paused. The response may still show the last calculated values.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$associate_array['symbol'] = 'BINANCE_FUTURE_ADA_USDT'; // string | Trading Pair
$associate_array['exchange_type'] = 'ASTER'; // string | Exchange

try {
    $result = $apiInstance->listCrossexPositions($associate_array);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExApi->listCrossexPositions: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

Note: the input parameter is an associative array with the keys listed as the parameter name below.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **symbol** | **string**| Trading Pair | [optional]
 **exchange_type** | **string**| Exchange | [optional]

### Return type

[**\GateApi\Model\CrossexPosition[]**](../Model/CrossexPosition.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## listCrossexSecurityPositions

> \GateApi\Model\CrossexSecurityPosition[] listCrossexSecurityPositions($symbol, $exchange_type)

List security positions

List stock and ETF positions. Rate limit: 200 requests per 10 seconds. Prices, position values, and unrealized profit and loss use the listing market currency: USD for US markets, HKD for Hong Kong, KRW for South Korea, and JPY for Japan.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$associate_array['symbol'] = 'US_STOCK_AAPL_USDT'; // string | Stock or ETF trading pair
$associate_array['exchange_type'] = 'US'; // string | Stock market (US/HK/KR/JP)

try {
    $result = $apiInstance->listCrossexSecurityPositions($associate_array);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExApi->listCrossexSecurityPositions: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

Note: the input parameter is an associative array with the keys listed as the parameter name below.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **symbol** | **string**| Stock or ETF trading pair | [optional]
 **exchange_type** | **string**| Stock market (US/HK/KR/JP) | [optional]

### Return type

[**\GateApi\Model\CrossexSecurityPosition[]**](../Model/CrossexSecurityPosition.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## listCrossexMarginPositions

> \GateApi\Model\CrossexMarginPosition[] listCrossexMarginPositions($symbol, $exchange_type)

Query Leveraged Positions

Rate Limit: 200 requests per 10 seconds

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$associate_array['symbol'] = 'BINANCE_MARGIN_ADA_USDT'; // string | Currency pair
$associate_array['exchange_type'] = 'BINANCE'; // string | Exchange

try {
    $result = $apiInstance->listCrossexMarginPositions($associate_array);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExApi->listCrossexMarginPositions: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

Note: the input parameter is an associative array with the keys listed as the parameter name below.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **symbol** | **string**| Currency pair | [optional]
 **exchange_type** | **string**| Exchange | [optional]

### Return type

[**\GateApi\Model\CrossexMarginPosition[]**](../Model/CrossexMarginPosition.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## listCrossexAdlRank

> \GateApi\Model\CrossexAdlRank listCrossexAdlRank($symbol)

Query ADL Position Reduction Ranking

Rate Limit: 200 requests per 10 seconds

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$symbol = 'BINANCE_FUTURE_ADA_USDT'; // string | Trading Pair

try {
    $result = $apiInstance->listCrossexAdlRank($symbol);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExApi->listCrossexAdlRank: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **symbol** | **string**| Trading Pair |

### Return type

[**\GateApi\Model\CrossexAdlRank**](../Model/CrossexAdlRank.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## listCrossexOpenOrders

> \GateApi\Model\CrossexOrder[] listCrossexOpenOrders($symbol, $exchange_type, $business_type)

Query All Current Open Orders

Rate Limit: 200 requests per 10 seconds

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$associate_array['symbol'] = 'BINANCE_FUTURE_ADA_USDT'; // string | Trading Pair
$associate_array['exchange_type'] = 'BINANCE'; // string | Exchange
$associate_array['business_type'] = 'FUTURE'; // string | Business Type

try {
    $result = $apiInstance->listCrossexOpenOrders($associate_array);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExApi->listCrossexOpenOrders: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

Note: the input parameter is an associative array with the keys listed as the parameter name below.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **symbol** | **string**| Trading Pair | [optional]
 **exchange_type** | **string**| Exchange | [optional]
 **business_type** | **string**| Business Type | [optional]

### Return type

[**\GateApi\Model\CrossexOrder[]**](../Model/CrossexOrder.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## listCrossexHistoryOrders

> \GateApi\Model\CrossexOrder[] listCrossexHistoryOrders($page, $limit, $symbol, $from, $to, $attributes, $order_id, $text)

Query order history

Rate Limit: 200 requests per 10 seconds

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$associate_array['page'] = 56; // int | Page number
$associate_array['limit'] = 56; // int | Maximum number of records returned in a single list
$associate_array['symbol'] = 'symbol_example'; // string | Currency pair
$associate_array['from'] = 56; // int | Start Millisecond Timestamp
$associate_array['to'] = 56; // int | End Millisecond Timestamp
$associate_array['attributes'] = 'attributes_example'; // string | Filter by order attribute. Separate multiple values with commas. Supported values are `COMMON` (regular order), `LIQ` (liquidation takeover order), `REDUCE` (position reduction during liquidation), `ADL` (auto-deleveraging order), `SETTLEMENT` (delisting settlement order), and `REBASE` (system-generated rebase order).
$associate_array['order_id'] = 56; // int | Filter by exact platform order ID. If `text` is also provided, records must match both filters.
$associate_array['text'] = 'text_example'; // string | Filter by an exact match on the client order ID (`text`).

try {
    $result = $apiInstance->listCrossexHistoryOrders($associate_array);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExApi->listCrossexHistoryOrders: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

Note: the input parameter is an associative array with the keys listed as the parameter name below.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**| Page number | [optional]
 **limit** | **int**| Maximum number of records returned in a single list | [optional]
 **symbol** | **string**| Currency pair | [optional]
 **from** | **int**| Start Millisecond Timestamp | [optional]
 **to** | **int**| End Millisecond Timestamp | [optional]
 **attributes** | **string**| Filter by order attribute. Separate multiple values with commas. Supported values are &#x60;COMMON&#x60; (regular order), &#x60;LIQ&#x60; (liquidation takeover order), &#x60;REDUCE&#x60; (position reduction during liquidation), &#x60;ADL&#x60; (auto-deleveraging order), &#x60;SETTLEMENT&#x60; (delisting settlement order), and &#x60;REBASE&#x60; (system-generated rebase order). | [optional]
 **order_id** | **int**| Filter by exact platform order ID. If &#x60;text&#x60; is also provided, records must match both filters. | [optional]
 **text** | **string**| Filter by an exact match on the client order ID (&#x60;text&#x60;). | [optional]

### Return type

[**\GateApi\Model\CrossexOrder[]**](../Model/CrossexOrder.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## listCrossexHistoryPositions

> \GateApi\Model\CrossexHistoricalPosition[] listCrossexHistoryPositions($page, $limit, $symbol, $from, $to)

Query Contract Position History

Rate Limit: 200 requests per 10 seconds

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$associate_array['page'] = 56; // int | Page number
$associate_array['limit'] = 56; // int | Maximum number returned by list, max 1000
$associate_array['symbol'] = 'symbol_example'; // string | Currency pair
$associate_array['from'] = 56; // int | Start Millisecond Timestamp
$associate_array['to'] = 56; // int | End Millisecond Timestamp

try {
    $result = $apiInstance->listCrossexHistoryPositions($associate_array);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExApi->listCrossexHistoryPositions: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

Note: the input parameter is an associative array with the keys listed as the parameter name below.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**| Page number | [optional]
 **limit** | **int**| Maximum number returned by list, max 1000 | [optional]
 **symbol** | **string**| Currency pair | [optional]
 **from** | **int**| Start Millisecond Timestamp | [optional]
 **to** | **int**| End Millisecond Timestamp | [optional]

### Return type

[**\GateApi\Model\CrossexHistoricalPosition[]**](../Model/CrossexHistoricalPosition.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## listCrossexHistoryMarginPositions

> \GateApi\Model\CrossexHistoricalMarginPosition[] listCrossexHistoryMarginPositions($page, $limit, $symbol, $from, $to)

Query Leveraged Position History

Rate Limit: 200 requests per 10 seconds

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$associate_array['page'] = 56; // int | Page number
$associate_array['limit'] = 56; // int | Maximum number returned by list, max 1000
$associate_array['symbol'] = 'symbol_example'; // string | Currency pair
$associate_array['from'] = 56; // int | Start Millisecond Timestamp
$associate_array['to'] = 56; // int | End Millisecond Timestamp

try {
    $result = $apiInstance->listCrossexHistoryMarginPositions($associate_array);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExApi->listCrossexHistoryMarginPositions: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

Note: the input parameter is an associative array with the keys listed as the parameter name below.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**| Page number | [optional]
 **limit** | **int**| Maximum number returned by list, max 1000 | [optional]
 **symbol** | **string**| Currency pair | [optional]
 **from** | **int**| Start Millisecond Timestamp | [optional]
 **to** | **int**| End Millisecond Timestamp | [optional]

### Return type

[**\GateApi\Model\CrossexHistoricalMarginPosition[]**](../Model/CrossexHistoricalMarginPosition.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## listCrossexHistoryMarginInterests

> \GateApi\Model\CrossexMarginInterestRecord[] listCrossexHistoryMarginInterests($symbol, $from, $to, $page, $limit, $exchange_type)

Query Leveraged Interest Deduction History

Rate Limit: 200 requests per 10 seconds

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$associate_array['symbol'] = 'symbol_example'; // string | Currency pair
$associate_array['from'] = 56; // int | Start Millisecond Timestamp
$associate_array['to'] = 56; // int | End Millisecond Timestamp
$associate_array['page'] = 56; // int | Page number
$associate_array['limit'] = 56; // int | Maximum number returned by list, max 1000
$associate_array['exchange_type'] = 'exchange_type_example'; // string | Exchange

try {
    $result = $apiInstance->listCrossexHistoryMarginInterests($associate_array);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExApi->listCrossexHistoryMarginInterests: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

Note: the input parameter is an associative array with the keys listed as the parameter name below.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **symbol** | **string**| Currency pair | [optional]
 **from** | **int**| Start Millisecond Timestamp | [optional]
 **to** | **int**| End Millisecond Timestamp | [optional]
 **page** | **int**| Page number | [optional]
 **limit** | **int**| Maximum number returned by list, max 1000 | [optional]
 **exchange_type** | **string**| Exchange | [optional]

### Return type

[**\GateApi\Model\CrossexMarginInterestRecord[]**](../Model/CrossexMarginInterestRecord.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## listCrossexHistoryTrades

> \GateApi\Model\CrossexTrade[] listCrossexHistoryTrades($page, $limit, $symbol, $from, $to, $order_id)

Query filled history

Rate limit: 200 requests per 10 seconds.  For stock and ETF fills, `price` is in the listing market's quote currency. Calculate the trade value in USDT before fees as `qty × price × fx_rate`. The response reports the fee amount in `fee` and the fee currency in `fee_coin`.  Trade history also includes system-generated fills from futures position adjustments (rebase). Use `order_id` to retrieve fills for a specific order.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$associate_array['page'] = 56; // int | Page number
$associate_array['limit'] = 56; // int | Maximum number returned by list, max 1000
$associate_array['symbol'] = 'symbol_example'; // string | Currency pair
$associate_array['from'] = 56; // int | Start Millisecond Timestamp
$associate_array['to'] = 56; // int | End Millisecond Timestamp
$associate_array['order_id'] = 56; // int | Return fills for the specified platform order ID.

try {
    $result = $apiInstance->listCrossexHistoryTrades($associate_array);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExApi->listCrossexHistoryTrades: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

Note: the input parameter is an associative array with the keys listed as the parameter name below.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**| Page number | [optional]
 **limit** | **int**| Maximum number returned by list, max 1000 | [optional]
 **symbol** | **string**| Currency pair | [optional]
 **from** | **int**| Start Millisecond Timestamp | [optional]
 **to** | **int**| End Millisecond Timestamp | [optional]
 **order_id** | **int**| Return fills for the specified platform order ID. | [optional]

### Return type

[**\GateApi\Model\CrossexTrade[]**](../Model/CrossexTrade.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## listCrossexAccountBook

> \GateApi\Model\CrossexAccountBookRecord[] listCrossexAccountBook($page, $limit, $coin, $statement_type, $from, $to)

Query Account Asset Change History

Rate Limit: 200 requests per 10 seconds

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$associate_array['page'] = 56; // int | Page number
$associate_array['limit'] = 56; // int | Maximum number returned by list, max 1000
$associate_array['coin'] = 'coin_example'; // string | Query by specified currency name
$associate_array['statement_type'] = 'statement_type_example'; // string | Bill entry type. The filter accepts the same values returned in the response.
$associate_array['from'] = 56; // int | Start Millisecond Timestamp
$associate_array['to'] = 56; // int | End Millisecond Timestamp

try {
    $result = $apiInstance->listCrossexAccountBook($associate_array);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExApi->listCrossexAccountBook: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

Note: the input parameter is an associative array with the keys listed as the parameter name below.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**| Page number | [optional]
 **limit** | **int**| Maximum number returned by list, max 1000 | [optional]
 **coin** | **string**| Query by specified currency name | [optional]
 **statement_type** | **string**| Bill entry type. The filter accepts the same values returned in the response. | [optional]
 **from** | **int**| Start Millisecond Timestamp | [optional]
 **to** | **int**| End Millisecond Timestamp | [optional]

### Return type

[**\GateApi\Model\CrossexAccountBookRecord[]**](../Model/CrossexAccountBookRecord.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## listCrossexCoinDiscountRate

> \GateApi\Model\CrossexCoinDiscountRate[] listCrossexCoinDiscountRate($coin, $exchange_type)

Query Currency Discount Rate

Rate Limit: 200 requests per 10 seconds

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$associate_array['coin'] = 'SOL'; // string | Query by specified currency name
$associate_array['exchange_type'] = 'OKX'; // string | OKX/GATE/BINANCE/BYBIT/KRAKEN/HYPERLIQUID/DERIBIT/LIGHTER

try {
    $result = $apiInstance->listCrossexCoinDiscountRate($associate_array);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExApi->listCrossexCoinDiscountRate: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

Note: the input parameter is an associative array with the keys listed as the parameter name below.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **coin** | **string**| Query by specified currency name | [optional]
 **exchange_type** | **string**| OKX/GATE/BINANCE/BYBIT/KRAKEN/HYPERLIQUID/DERIBIT/LIGHTER | [optional]

### Return type

[**\GateApi\Model\CrossexCoinDiscountRate[]**](../Model/CrossexCoinDiscountRate.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## listCrossexMarketTickers

> \GateApi\Model\InlineResponse2001[] listCrossexMarketTickers($symbols)

Get exchange tickers

Rate limit: 1 request per second - Margin trading pairs cannot be passed directly as parameters. For example, `GATE_MARGIN_BTC_USDT` is invalid.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$associate_array['symbols'] = 'GATE_SPOT_BTC_USDT,GATE_FUTURE_BTC_USDT'; // string | Trading Pair List, multiple separated by commas

try {
    $result = $apiInstance->listCrossexMarketTickers($associate_array);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExApi->listCrossexMarketTickers: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

Note: the input parameter is an associative array with the keys listed as the parameter name below.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **symbols** | **string**| Trading Pair List, multiple separated by commas | [optional]

### Return type

[**\GateApi\Model\InlineResponse2001[]**](../Model/InlineResponse2001.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## listCrossexMarketFundingInfo

> \GateApi\Model\InlineResponse2002[] listCrossexMarketFundingInfo($symbols)

Get exchange futures funding rate information

Rate limit: 1 request per second - For `Deribit`, `funding_rate` is the current real-time rate calculated over an 8-hour period.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$associate_array['symbols'] = 'symbols_example'; // string | Trading Pair List, multiple separated by commas

try {
    $result = $apiInstance->listCrossexMarketFundingInfo($associate_array);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExApi->listCrossexMarketFundingInfo: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

Note: the input parameter is an associative array with the keys listed as the parameter name below.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **symbols** | **string**| Trading Pair List, multiple separated by commas | [optional]

### Return type

[**\GateApi\Model\InlineResponse2002[]**](../Model/InlineResponse2002.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


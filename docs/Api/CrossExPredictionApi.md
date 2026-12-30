# GateApi\CrossExPredictionApi

All URIs are relative to *https://api.gateio.ws/api/v4*

Method | HTTP request | Description
------------- | ------------- | -------------
[**listCrossexPredictionRuleSymbols**](CrossExPredictionApi.md#listCrossexPredictionRuleSymbols) | **GET** /crossex/prediction/rule/symbols | List prediction market trading rules
[**getCrossexFundAccount**](CrossExPredictionApi.md#getCrossexFundAccount) | **GET** /crossex/fund_accounts | Get prediction market account balances
[**createCrossexPredictionOrder**](CrossExPredictionApi.md#createCrossexPredictionOrder) | **POST** /crossex/prediction/orders | Place a prediction market order
[**getCrossexPredictionOrder**](CrossExPredictionApi.md#getCrossexPredictionOrder) | **GET** /crossex/prediction/orders/{order_id} | Get a prediction market order
[**cancelCrossexPredictionOrder**](CrossExPredictionApi.md#cancelCrossexPredictionOrder) | **DELETE** /crossex/prediction/orders/{order_id} | Cancel a prediction market order
[**listCrossexPredictionOpenOrders**](CrossExPredictionApi.md#listCrossexPredictionOpenOrders) | **GET** /crossex/prediction/open_orders | List open prediction market orders
[**listCrossexPredictionPositions**](CrossExPredictionApi.md#listCrossexPredictionPositions) | **GET** /crossex/prediction/positions | List current prediction market positions
[**listCrossexPredictionHistoryOrders**](CrossExPredictionApi.md#listCrossexPredictionHistoryOrders) | **GET** /crossex/prediction/history_orders | List historical prediction market orders
[**listCrossexPredictionHistoryTrades**](CrossExPredictionApi.md#listCrossexPredictionHistoryTrades) | **GET** /crossex/prediction/history_trades | List prediction market trades
[**listCrossexPredictionHistoryPositions**](CrossExPredictionApi.md#listCrossexPredictionHistoryPositions) | **GET** /crossex/prediction/history_positions | List historical prediction market positions
[**listCrossexFundAccountBook**](CrossExPredictionApi.md#listCrossexFundAccountBook) | **GET** /crossex/fund_account_book | List prediction market account entries


## listCrossexPredictionRuleSymbols

> \GateApi\Model\CrossexPredictionSymbolInfo[] listCrossexPredictionRuleSymbols($symbols)

List prediction market trading rules

Returns the market question, outcome names, asset IDs, trading increments, and minimum order requirements. Use the full symbol returned here when placing an order. Rate limit: 200 requests per 10 seconds.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExPredictionApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$associate_array['symbols'] = 'POLYMARKET_123456'; // string | Comma-separated list of market symbols. Omit this parameter to return all markets.

try {
    $result = $apiInstance->listCrossexPredictionRuleSymbols($associate_array);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExPredictionApi->listCrossexPredictionRuleSymbols: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

Note: the input parameter is an associative array with the keys listed as the parameter name below.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **symbols** | **string**| Comma-separated list of market symbols. Omit this parameter to return all markets. | [optional]

### Return type

[**\GateApi\Model\CrossexPredictionSymbolInfo[]**](../Model/CrossexPredictionSymbolInfo.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## getCrossexFundAccount

> \GateApi\Model\CrossexFundAccount getCrossexFundAccount()

Get prediction market account balances

Returns the total and available balances for each currency in the current account. Rate limit: 200 requests per 10 seconds.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExPredictionApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getCrossexFundAccount();
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExPredictionApi->getCrossexFundAccount: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\GateApi\Model\CrossexFundAccount**](../Model/CrossexFundAccount.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## createCrossexPredictionOrder

> \GateApi\Model\CrossexOrderActionResponse createCrossexPredictionOrder($crossex_prediction_order_request)

Place a prediction market order

For a limit order, specify qty and price. The order value must be at least min_notional. For a market buy, specify the USDC amount in quote_qty. For a market sell, specify the number of shares in qty. After receiving the order ID, query the order to check its fill status. Rate limit: 100 requests per 10 seconds.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExPredictionApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$crossex_prediction_order_request = new \GateApi\Model\CrossexPredictionOrderRequest(); // \GateApi\Model\CrossexPredictionOrderRequest | 

try {
    $result = $apiInstance->createCrossexPredictionOrder($crossex_prediction_order_request);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExPredictionApi->createCrossexPredictionOrder: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **crossex_prediction_order_request** | [**\GateApi\Model\CrossexPredictionOrderRequest**](../Model/CrossexPredictionOrderRequest.md)|  |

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


## getCrossexPredictionOrder

> \GateApi\Model\CrossexPredictionOrder getCrossexPredictionOrder($order_id)

Get a prediction market order

Look up an open or historical order by system or client order ID. Rate limit: 200 requests per 10 seconds.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExPredictionApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$order_id = 'order_id_example'; // string | System order ID or client order ID (text)

try {
    $result = $apiInstance->getCrossexPredictionOrder($order_id);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExPredictionApi->getCrossexPredictionOrder: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **string**| System order ID or client order ID (text) |

### Return type

[**\GateApi\Model\CrossexPredictionOrder**](../Model/CrossexPredictionOrder.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## cancelCrossexPredictionOrder

> \GateApi\Model\CrossexOrderActionResponse cancelCrossexPredictionOrder($order_id)

Cancel a prediction market order

Cancel an order that has not reached a final state. After the cancellation request is accepted, query the order to confirm its final status. Rate limit: 100 requests per 10 seconds.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExPredictionApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$order_id = 'order_id_example'; // string | System order ID or client order ID (text)

try {
    $result = $apiInstance->cancelCrossexPredictionOrder($order_id);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExPredictionApi->cancelCrossexPredictionOrder: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **string**| System order ID or client order ID (text) |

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


## listCrossexPredictionOpenOrders

> \GateApi\Model\CrossexPredictionOrder[] listCrossexPredictionOpenOrders($symbol, $exchange_type)

List open prediction market orders

Returns orders that have not reached a final state. Filter by market or exchange. Rate limit: 200 requests per 10 seconds.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExPredictionApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$associate_array['symbol'] = 'symbol_example'; // string | Market symbol, such as POLYMARKET_123456
$associate_array['exchange_type'] = 'exchange_type_example'; // string | Exchange, such as POLYMARKET

try {
    $result = $apiInstance->listCrossexPredictionOpenOrders($associate_array);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExPredictionApi->listCrossexPredictionOpenOrders: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

Note: the input parameter is an associative array with the keys listed as the parameter name below.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **symbol** | **string**| Market symbol, such as POLYMARKET_123456 | [optional]
 **exchange_type** | **string**| Exchange, such as POLYMARKET | [optional]

### Return type

[**\GateApi\Model\CrossexPredictionOrder[]**](../Model/CrossexPredictionOrder.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## listCrossexPredictionPositions

> \GateApi\Model\CrossexPredictionPosition[] listCrossexPredictionPositions($symbol, $exchange_type)

List current prediction market positions

Returns only positions with a positive share balance, newest first by creation time. Rate limit: 200 requests per 10 seconds.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExPredictionApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$associate_array['symbol'] = 'symbol_example'; // string | Market symbol, such as POLYMARKET_123456
$associate_array['exchange_type'] = 'exchange_type_example'; // string | Exchange, such as POLYMARKET

try {
    $result = $apiInstance->listCrossexPredictionPositions($associate_array);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExPredictionApi->listCrossexPredictionPositions: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

Note: the input parameter is an associative array with the keys listed as the parameter name below.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **symbol** | **string**| Market symbol, such as POLYMARKET_123456 | [optional]
 **exchange_type** | **string**| Exchange, such as POLYMARKET | [optional]

### Return type

[**\GateApi\Model\CrossexPredictionPosition[]**](../Model/CrossexPredictionPosition.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## listCrossexPredictionHistoryOrders

> \GateApi\Model\CrossexPredictionOrder[] listCrossexPredictionHistoryOrders($symbol, $order_id, $text, $attributes, $from, $to, $page, $limit)

List historical prediction market orders

All supplied filters apply together. Results are sorted by creation time, newest first. The earliest allowed time is 2025-01-01 00:00:00 UTC. If both bounds are set, from must not be later than to. Rate limit: 200 requests per 10 seconds.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExPredictionApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$associate_array['symbol'] = 'symbol_example'; // string | Market symbol, such as POLYMARKET_123456
$associate_array['order_id'] = 56; // int | System order ID
$associate_array['text'] = 'text_example'; // string | User-defined Order ID
$associate_array['attributes'] = 'attributes_example'; // string | Comma-separated order attributes. COMMON denotes a regular order and PREDICTION_SETTLEMENT denotes a settlement order.
$associate_array['from'] = 56; // int | Start timestamp in milliseconds, inclusive
$associate_array['to'] = 56; // int | End timestamp in milliseconds, inclusive
$associate_array['page'] = 1; // int | Page number, starting from 1
$associate_array['limit'] = 100; // int | Records per page

try {
    $result = $apiInstance->listCrossexPredictionHistoryOrders($associate_array);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExPredictionApi->listCrossexPredictionHistoryOrders: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

Note: the input parameter is an associative array with the keys listed as the parameter name below.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **symbol** | **string**| Market symbol, such as POLYMARKET_123456 | [optional]
 **order_id** | **int**| System order ID | [optional]
 **text** | **string**| User-defined Order ID | [optional]
 **attributes** | **string**| Comma-separated order attributes. COMMON denotes a regular order and PREDICTION_SETTLEMENT denotes a settlement order. | [optional]
 **from** | **int**| Start timestamp in milliseconds, inclusive | [optional]
 **to** | **int**| End timestamp in milliseconds, inclusive | [optional]
 **page** | **int**| Page number, starting from 1 | [optional] [default to 1]
 **limit** | **int**| Records per page | [optional] [default to 100]

### Return type

[**\GateApi\Model\CrossexPredictionOrder[]**](../Model/CrossexPredictionOrder.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## listCrossexPredictionHistoryTrades

> \GateApi\Model\CrossexPredictionTransaction[] listCrossexPredictionHistoryTrades($symbol, $order_id, $from, $to, $page, $limit)

List prediction market trades

Returns the price, number of shares, fee, and realized PnL for each fill. Results are sorted by creation time, newest first. The earliest allowed time is 2025-01-01 00:00:00 UTC. If both bounds are set, from must not be later than to. Rate limit: 200 requests per 10 seconds.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExPredictionApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$associate_array['symbol'] = 'symbol_example'; // string | Market symbol, such as POLYMARKET_123456
$associate_array['order_id'] = 56; // int | System order ID
$associate_array['from'] = 56; // int | Start timestamp in milliseconds, inclusive
$associate_array['to'] = 56; // int | End timestamp in milliseconds, inclusive
$associate_array['page'] = 1; // int | Page number, starting from 1
$associate_array['limit'] = 100; // int | Records per page

try {
    $result = $apiInstance->listCrossexPredictionHistoryTrades($associate_array);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExPredictionApi->listCrossexPredictionHistoryTrades: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

Note: the input parameter is an associative array with the keys listed as the parameter name below.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **symbol** | **string**| Market symbol, such as POLYMARKET_123456 | [optional]
 **order_id** | **int**| System order ID | [optional]
 **from** | **int**| Start timestamp in milliseconds, inclusive | [optional]
 **to** | **int**| End timestamp in milliseconds, inclusive | [optional]
 **page** | **int**| Page number, starting from 1 | [optional] [default to 1]
 **limit** | **int**| Records per page | [optional] [default to 100]

### Return type

[**\GateApi\Model\CrossexPredictionTransaction[]**](../Model/CrossexPredictionTransaction.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## listCrossexPredictionHistoryPositions

> \GateApi\Model\CrossexPredictionPositionHistory[] listCrossexPredictionHistoryPositions($symbol, $from, $to, $page, $limit)

List historical prediction market positions

Returns records of partial and full position closures. Results are sorted by creation time, newest first. The earliest allowed time is 2025-01-01 00:00:00 UTC. If both bounds are set, from must not be later than to. Rate limit: 200 requests per 10 seconds.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExPredictionApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$associate_array['symbol'] = 'symbol_example'; // string | Market symbol, such as POLYMARKET_123456
$associate_array['from'] = 56; // int | Start timestamp in milliseconds, inclusive
$associate_array['to'] = 56; // int | End timestamp in milliseconds, inclusive
$associate_array['page'] = 1; // int | Page number, starting from 1
$associate_array['limit'] = 100; // int | Records per page

try {
    $result = $apiInstance->listCrossexPredictionHistoryPositions($associate_array);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExPredictionApi->listCrossexPredictionHistoryPositions: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

Note: the input parameter is an associative array with the keys listed as the parameter name below.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **symbol** | **string**| Market symbol, such as POLYMARKET_123456 | [optional]
 **from** | **int**| Start timestamp in milliseconds, inclusive | [optional]
 **to** | **int**| End timestamp in milliseconds, inclusive | [optional]
 **page** | **int**| Page number, starting from 1 | [optional] [default to 1]
 **limit** | **int**| Records per page | [optional] [default to 100]

### Return type

[**\GateApi\Model\CrossexPredictionPositionHistory[]**](../Model/CrossexPredictionPositionHistory.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## listCrossexFundAccountBook

> \GateApi\Model\CrossexFundAccountBook[] listCrossexFundAccountBook($coin, $statement_type, $from, $to, $page, $limit)

List prediction market account entries

Returns the balance change and resulting balance for each entry. Results are sorted by creation time, newest first. The earliest allowed time is 2025-01-01 00:00:00 UTC. If both bounds are set, from must not be later than to. Rate limit: 200 requests per 10 seconds.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\CrossExPredictionApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$associate_array['coin'] = 'coin_example'; // string | Currency, such as USDC
$associate_array['statement_type'] = 'statement_type_example'; // string | Entry type. TRANSFER_IN and TRANSFER_OUT denote incoming and outgoing transfers, TRANSACTION denotes a trade, TRADING_FEE denotes a trading fee, and OTHER covers other entries.
$associate_array['from'] = 56; // int | Start timestamp in milliseconds, inclusive
$associate_array['to'] = 56; // int | End timestamp in milliseconds, inclusive
$associate_array['page'] = 1; // int | Page number, starting from 1
$associate_array['limit'] = 100; // int | Records per page

try {
    $result = $apiInstance->listCrossexFundAccountBook($associate_array);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling CrossExPredictionApi->listCrossexFundAccountBook: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

Note: the input parameter is an associative array with the keys listed as the parameter name below.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **coin** | **string**| Currency, such as USDC | [optional]
 **statement_type** | **string**| Entry type. TRANSFER_IN and TRANSFER_OUT denote incoming and outgoing transfers, TRANSACTION denotes a trade, TRADING_FEE denotes a trading fee, and OTHER covers other entries. | [optional]
 **from** | **int**| Start timestamp in milliseconds, inclusive | [optional]
 **to** | **int**| End timestamp in milliseconds, inclusive | [optional]
 **page** | **int**| Page number, starting from 1 | [optional] [default to 1]
 **limit** | **int**| Records per page | [optional] [default to 100]

### Return type

[**\GateApi\Model\CrossexFundAccountBook[]**](../Model/CrossexFundAccountBook.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


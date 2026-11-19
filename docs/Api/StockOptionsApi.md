# GateApi\StockOptionsApi

All URIs are relative to *https://api.gateio.ws/api/v4*

Method | HTTP request | Description
------------- | ------------- | -------------
[**queryOptionFeeRate**](StockOptionsApi.md#queryOptionFeeRate) | **GET** /stock_options/fee-rate | Get option trading fee rates
[**queryOptionSymbols**](StockOptionsApi.md#queryOptionSymbols) | **GET** /stock_options/underlyings | List option underlyings
[**queryOptionContracts**](StockOptionsApi.md#queryOptionContracts) | **GET** /stock_options/contracts | List option contracts
[**queryOptionExpirations**](StockOptionsApi.md#queryOptionExpirations) | **GET** /stock_options/market/expirations | List option expiration dates
[**queryOptionChain**](StockOptionsApi.md#queryOptionChain) | **GET** /stock_options/market/chain | Get the option chain
[**queryOptionOrderBook**](StockOptionsApi.md#queryOptionOrderBook) | **GET** /stock_options/market/{symbol}/orderbook | Get the option order book
[**queryOptionPositions**](StockOptionsApi.md#queryOptionPositions) | **GET** /stock_options/positions | List current option positions
[**closeOptionPosition**](StockOptionsApi.md#closeOptionPosition) | **POST** /stock_options/positions/close | Close an option position
[**queryOptionOrderList**](StockOptionsApi.md#queryOptionOrderList) | **GET** /stock_options/orders | List current option orders
[**createOptionOrder**](StockOptionsApi.md#createOptionOrder) | **POST** /stock_options/orders | Create an option order
[**cancelAllOptionOrders**](StockOptionsApi.md#cancelAllOptionOrders) | **DELETE** /stock_options/orders | Cancel all option limit orders
[**queryOptionOrderDetail**](StockOptionsApi.md#queryOptionOrderDetail) | **GET** /stock_options/orders/{order_id} | Get option order details
[**updateOptionOrder**](StockOptionsApi.md#updateOptionOrder) | **PUT** /stock_options/orders/{order_id} | Amend an option limit order
[**cancelOptionOrder**](StockOptionsApi.md#cancelOptionOrder) | **DELETE** /stock_options/orders/{order_id} | Cancel an option limit order
[**queryOptionOrderHistory**](StockOptionsApi.md#queryOptionOrderHistory) | **GET** /stock_options/orders/history | List historical option orders


## queryOptionFeeRate

> \GateApi\Model\StockOptionConfigResponse queryOptionFeeRate()

Get option trading fee rates

Query the fee configuration for options trading before placing an order. Returns the rates and applicable minimum and maximum fees for SEC, TAF, OCC, ORF and CAT charges.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


$apiInstance = new GateApi\Api\StockOptionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);

try {
    $result = $apiInstance->queryOptionFeeRate();
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling StockOptionsApi->queryOptionFeeRate: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\GateApi\Model\StockOptionConfigResponse**](../Model/StockOptionConfigResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## queryOptionSymbols

> \GateApi\Model\StockOptionSymbolListResponse queryOptionSymbols($underlyings)

List option underlyings

Query available option underlyings before looking up contracts, expiration dates and option chains. Returns underlying symbols, names, multilingual descriptions, icons, price precision and order quantity limits. `underlyings` accepts multiple comma-separated symbols; omit it to query all available underlyings.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


$apiInstance = new GateApi\Api\StockOptionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$associate_array['underlyings'] = 'AAPL,TSLA'; // string | Comma-separated option underlying symbols, for example AAPL,TSLA. Omit to query all available underlyings.

try {
    $result = $apiInstance->queryOptionSymbols($associate_array);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling StockOptionsApi->queryOptionSymbols: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

Note: the input parameter is an associative array with the keys listed as the parameter name below.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **underlyings** | **string**| Comma-separated option underlying symbols, for example AAPL,TSLA. Omit to query all available underlyings. | [optional]

### Return type

[**\GateApi\Model\StockOptionSymbolListResponse**](../Model/StockOptionSymbolListResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## queryOptionContracts

> \GateApi\Model\StockOptionContractListResponse queryOptionContracts($underlying, $exchange, $expiration_date, $option_type, $page, $page_size)

List option contracts

Query option contracts for an underlying, including contract symbols, strike prices, expiration dates and trading rules. `underlying` is required. Filter by expiration date and call or put type; only US market (`us`) contracts are currently available. Results are paginated in ascending contract symbol order, with total records, total pages and the current page. The default and maximum `page_size` are both 1000. Use price precision and minimum and maximum order quantities to check an order before submission.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


$apiInstance = new GateApi\Api\StockOptionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$associate_array['underlying'] = 'AAPL'; // string | Option underlying symbol, for example AAPL. This is one underlying symbol, not an option contract symbol.
$associate_array['exchange'] = 'us'; // string | Trading market filter. Only US market (us) contracts are currently available. Omitted or empty values use us. - us: US market.
$associate_array['expiration_date'] = new \DateTime("2026-08-14"); // \DateTime | Option expiration date in YYYY-MM-DD format. Omit to disable expiration date filtering.
$associate_array['option_type'] = new \GateApi\Model\\GateApi\Model\StockOptionOptionType(); // \GateApi\Model\StockOptionOptionType | Option type filter for the contract list. Omit for both types. - call: Call option. - put: Put option.
$associate_array['page'] = 1; // int | Page number, starting from 1. Defaults to 1 when omitted.
$associate_array['page_size'] = 1000; // int | Contracts per page. Defaults to 1000 when omitted; values above 1000 are capped at 1000.

try {
    $result = $apiInstance->queryOptionContracts($associate_array);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling StockOptionsApi->queryOptionContracts: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

Note: the input parameter is an associative array with the keys listed as the parameter name below.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **underlying** | **string**| Option underlying symbol, for example AAPL. This is one underlying symbol, not an option contract symbol. |
 **exchange** | **string**| Trading market filter. Only US market (us) contracts are currently available. Omitted or empty values use us. - us: US market. | [optional]
 **expiration_date** | **\DateTime**| Option expiration date in YYYY-MM-DD format. Omit to disable expiration date filtering. | [optional]
 **option_type** | [**\GateApi\Model\StockOptionOptionType**](../Model/.md)| Option type filter for the contract list. Omit for both types. - call: Call option. - put: Put option. | [optional]
 **page** | **int**| Page number, starting from 1. Defaults to 1 when omitted. | [optional] [default to 1]
 **page_size** | **int**| Contracts per page. Defaults to 1000 when omitted; values above 1000 are capped at 1000. | [optional] [default to 1000]

### Return type

[**\GateApi\Model\StockOptionContractListResponse**](../Model/StockOptionContractListResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## queryOptionExpirations

> \GateApi\Model\StockOptionExpirationListResponse queryOptionExpirations($underlying)

List option expiration dates

Query expiration dates for an option underlying before selecting a contract expiration. `underlying` is required. Returns dates and their Unix timestamps; use the selected date to query the option chain.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


$apiInstance = new GateApi\Api\StockOptionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$underlying = 'AAPL'; // string | Option underlying symbol, for example AAPL. This is one underlying symbol, not an option contract symbol.

try {
    $result = $apiInstance->queryOptionExpirations($underlying);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling StockOptionsApi->queryOptionExpirations: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **underlying** | **string**| Option underlying symbol, for example AAPL. This is one underlying symbol, not an option contract symbol. |

### Return type

[**\GateApi\Model\StockOptionExpirationListResponse**](../Model/StockOptionExpirationListResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## queryOptionChain

> \GateApi\Model\StockOptionOptionChainResponse queryOptionChain($underlying, $expiration_date, $option_type)

Get the option chain

Query option quotes at different strike prices for the same underlying and expiration date to compare call and put contracts. `underlying` and `expiration_date` are required. Set `option_type` to `call` or `put` to filter; omit it or use `all` for both types. Returns contract symbols, strike prices, bid and ask quotes, last prices, mark prices, implied volatility and Greeks.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


$apiInstance = new GateApi\Api\StockOptionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$associate_array['underlying'] = 'AAPL'; // string | Option underlying symbol, for example AAPL. This is one underlying symbol, not an option contract symbol.
$associate_array['expiration_date'] = new \DateTime("2026-08-14"); // \DateTime | Required option expiration date in YYYY-MM-DD format, obtained from the expiration date list.
$associate_array['option_type'] = 'option_type_example'; // string | Option type filter for the option chain. - call: Call options only. - put: Put options only. - all: Both types, equivalent to omitting this parameter.

try {
    $result = $apiInstance->queryOptionChain($associate_array);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling StockOptionsApi->queryOptionChain: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

Note: the input parameter is an associative array with the keys listed as the parameter name below.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **underlying** | **string**| Option underlying symbol, for example AAPL. This is one underlying symbol, not an option contract symbol. |
 **expiration_date** | **\DateTime**| Required option expiration date in YYYY-MM-DD format, obtained from the expiration date list. |
 **option_type** | **string**| Option type filter for the option chain. - call: Call options only. - put: Put options only. - all: Both types, equivalent to omitting this parameter. | [optional]

### Return type

[**\GateApi\Model\StockOptionOptionChainResponse**](../Model/StockOptionOptionChainResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## queryOptionOrderBook

> \GateApi\Model\StockOptionOrderBookResponse queryOptionOrderBook($symbol)

Get the option order book

Query the best bid and ask for an option contract. `symbol` is the option contract symbol. Each of `bids` and `asks` contains at most one price level, without order quantities. A side without an available quote is an empty array. Both sides are empty arrays when the contract is not found.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


$apiInstance = new GateApi\Api\StockOptionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);
$symbol = 'AAPL260814P00130000'; // string | Option contract symbol

try {
    $result = $apiInstance->queryOptionOrderBook($symbol);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling StockOptionsApi->queryOptionOrderBook: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **symbol** | **string**| Option contract symbol |

### Return type

[**\GateApi\Model\StockOptionOrderBookResponse**](../Model/StockOptionOrderBookResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## queryOptionPositions

> \GateApi\Model\StockOptionPositionListResponse queryOptionPositions($underlying, $symbol, $price_type)

List current option positions

Query the current user's option positions, market values and profit and loss. Filter by `underlying` or `symbol`. A specified `symbol` must identify an existing option contract; no position returns an empty list. `price_type` selects the price for market value, unrealized PnL and today's PnL: `latest` (default) uses the last traded price; `mark` uses the mark price. Aggregate `today_pnl` includes current positions and contracts fully closed today. Results are sorted by `open_time` descending, then `symbol` ascending.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\StockOptionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$associate_array['underlying'] = 'AAPL'; // string | Option underlying symbol, for example AAPL. Omit to disable underlying filtering. Current orders support only one underlying.
$associate_array['symbol'] = 'AAPL260814P00130000'; // string | Full option contract symbol, for example AAPL260814P00130000. Omit to disable contract filtering.
$associate_array['price_type'] = new \GateApi\Model\\GateApi\Model\StockOptionPositionPnlPriceType(); // \GateApi\Model\StockOptionPositionPnlPriceType | Valuation price type for position market value, unrealized PnL, and daily PnL. Options: `latest` (last traded price) or `mark` (mark price). Defaults to `latest` when omitted or empty.

try {
    $result = $apiInstance->queryOptionPositions($associate_array);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling StockOptionsApi->queryOptionPositions: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

Note: the input parameter is an associative array with the keys listed as the parameter name below.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **underlying** | **string**| Option underlying symbol, for example AAPL. Omit to disable underlying filtering. Current orders support only one underlying. | [optional]
 **symbol** | **string**| Full option contract symbol, for example AAPL260814P00130000. Omit to disable contract filtering. | [optional]
 **price_type** | [**\GateApi\Model\StockOptionPositionPnlPriceType**](../Model/.md)| Valuation price type for position market value, unrealized PnL, and daily PnL. Options: &#x60;latest&#x60; (last traded price) or &#x60;mark&#x60; (mark price). Defaults to &#x60;latest&#x60; when omitted or empty. | [optional]

### Return type

[**\GateApi\Model\StockOptionPositionListResponse**](../Model/StockOptionPositionListResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## closeOptionPosition

> \GateApi\Model\StockOptionClosePositionResponse closeOptionPosition($stock_option_close_position_request)

Close an option position

Submit a closing order for part or all of an option position. `symbol` and `quantity` are required. The positive quantity must not exceed the available position and must satisfy the contract's minimum, maximum and quantity increment rules. Omit `order_type` or pass an empty value for a `market` order. A `limit` order requires a positive `price`; a market order ignores `price`. The closing side is derived from the position and time in force is fixed to `day`. The response returns the closing `order_id`; query the order for its subsequent status.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\StockOptionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$stock_option_close_position_request = new \GateApi\Model\StockOptionClosePositionRequest(); // \GateApi\Model\StockOptionClosePositionRequest | 

try {
    $result = $apiInstance->closeOptionPosition($stock_option_close_position_request);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling StockOptionsApi->closeOptionPosition: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **stock_option_close_position_request** | [**\GateApi\Model\StockOptionClosePositionRequest**](../Model/StockOptionClosePositionRequest.md)|  |

### Return type

[**\GateApi\Model\StockOptionClosePositionResponse**](../Model/StockOptionClosePositionResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## queryOptionOrderList

> \GateApi\Model\StockOptionOrderListResponse queryOptionOrderList($underlying, $symbol, $side)

List current option orders

Query the current user's unfinished option orders, including open and partially filled orders. Filter by `underlying`, `symbol` or `side`. `underlying` accepts only one symbol, not a comma-separated list. `status` includes only 1 (new) and 2 (partially filled). Query order history for terminal orders. Matching orders are sorted by creation time `time_setup` descending. This endpoint has no pagination parameters.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\StockOptionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$associate_array['underlying'] = 'AAPL'; // string | Option underlying symbol, for example AAPL. Omit to disable underlying filtering. Current orders support only one underlying.
$associate_array['symbol'] = 'AAPL260814P00130000'; // string | Full option contract symbol, for example AAPL260814P00130000. Omit to disable contract filtering.
$associate_array['side'] = new \GateApi\Model\\GateApi\Model\StockOptionOrderListSide(); // \GateApi\Model\StockOptionOrderListSide | Order side filter. Omit to query both sides. - 1: Sell orders only. - 2: Buy orders only.

try {
    $result = $apiInstance->queryOptionOrderList($associate_array);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling StockOptionsApi->queryOptionOrderList: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

Note: the input parameter is an associative array with the keys listed as the parameter name below.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **underlying** | **string**| Option underlying symbol, for example AAPL. Omit to disable underlying filtering. Current orders support only one underlying. | [optional]
 **symbol** | **string**| Full option contract symbol, for example AAPL260814P00130000. Omit to disable contract filtering. | [optional]
 **side** | [**\GateApi\Model\StockOptionOrderListSide**](../Model/.md)| Order side filter. Omit to query both sides. - 1: Sell orders only. - 2: Buy orders only. | [optional]

### Return type

[**\GateApi\Model\StockOptionOrderListResponse**](../Model/StockOptionOrderListResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## createOptionOrder

> \GateApi\Model\StockOptionPutOrderResponse createOptionOrder($stock_option_put_order_request)

Create an option order

Submit a buy or sell order for an option contract and return the order ID on success. `symbol`, `side`, `order_type`, `time_in_force` and `quantity` are required. `side` is 1 (sell) or 2 (buy). Limit orders require a positive `price` and support `day` or `gtc`. Market orders ignore `price` and support only `day`. Quantity is a positive decimal string within the contract's minimum and maximum order quantities. Sell orders require sufficient available long positions. `client_order_id` is optional and is generated automatically when omitted or whitespace-only. Query current orders or order details to track the returned order ID.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\StockOptionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$stock_option_put_order_request = new \GateApi\Model\StockOptionPutOrderRequest(); // \GateApi\Model\StockOptionPutOrderRequest | 

try {
    $result = $apiInstance->createOptionOrder($stock_option_put_order_request);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling StockOptionsApi->createOptionOrder: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **stock_option_put_order_request** | [**\GateApi\Model\StockOptionPutOrderRequest**](../Model/StockOptionPutOrderRequest.md)|  |

### Return type

[**\GateApi\Model\StockOptionPutOrderResponse**](../Model/StockOptionPutOrderResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## cancelAllOptionOrders

> \GateApi\Model\StockOptionCancelAllOrdersResponse cancelAllOptionOrders($stock_option_cancel_all_orders_request)

Cancel all option limit orders

Cancel all or a filtered set of the current user's option limit orders. The request body may be omitted or an empty object. Without filters, all limit orders are cancelled. Filter by `underlying`, `symbol` or `side`. `side` supports 1 (sell) and 2 (buy); omit it to include both sides. The response reports the cancellation request result. Query the orders to confirm their subsequent status.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\StockOptionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$stock_option_cancel_all_orders_request = new \GateApi\Model\StockOptionCancelAllOrdersRequest(); // \GateApi\Model\StockOptionCancelAllOrdersRequest | 

try {
    $result = $apiInstance->cancelAllOptionOrders($stock_option_cancel_all_orders_request);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling StockOptionsApi->cancelAllOptionOrders: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **stock_option_cancel_all_orders_request** | [**\GateApi\Model\StockOptionCancelAllOrdersRequest**](../Model/StockOptionCancelAllOrdersRequest.md)|  | [optional]

### Return type

[**\GateApi\Model\StockOptionCancelAllOrdersResponse**](../Model/StockOptionCancelAllOrdersResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## queryOptionOrderDetail

> \GateApi\Model\StockOptionOrderDetailResponse queryOptionOrderDetail($order_id)

Get option order details

Query one of the current user's orders by ID to track its status, filled quantity and average fill price. `order_id` is required and must be a positive integer represented as a string. Both current and finished orders can be queried, without filtering by terminal status. Returns price, quantity, filled quantity, status description, average fill price, fees and timestamps.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\StockOptionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$order_id = '8000000001'; // string | Option order ID as a positive integer string, obtained from order submission or query results.

try {
    $result = $apiInstance->queryOptionOrderDetail($order_id);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling StockOptionsApi->queryOptionOrderDetail: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **string**| Option order ID as a positive integer string, obtained from order submission or query results. |

### Return type

[**\GateApi\Model\StockOptionOrderDetailResponse**](../Model/StockOptionOrderDetailResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## updateOptionOrder

> \GateApi\Model\StockOptionUpdateOrderResponse updateOptionOrder($order_id, $stock_option_update_order_request)

Amend an option limit order

Update the price and total quantity of one of the current user's option limit orders. The path `order_id` and body `price` and `quantity` are required. Market orders cannot be amended. `quantity` is the new total order quantity, not the remaining unfilled quantity, and must be at least `filled_quantity`. Amending a sell order also requires sufficient available positions for the new unfilled quantity. Returns the order ID; query the order for its subsequent status.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\StockOptionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$order_id = '72057594037983901'; // string | Option order ID as a positive integer string, obtained from order submission or query results.
$stock_option_update_order_request = new \GateApi\Model\StockOptionUpdateOrderRequest(); // \GateApi\Model\StockOptionUpdateOrderRequest | 

try {
    $result = $apiInstance->updateOptionOrder($order_id, $stock_option_update_order_request);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling StockOptionsApi->updateOptionOrder: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **string**| Option order ID as a positive integer string, obtained from order submission or query results. |
 **stock_option_update_order_request** | [**\GateApi\Model\StockOptionUpdateOrderRequest**](../Model/StockOptionUpdateOrderRequest.md)|  |

### Return type

[**\GateApi\Model\StockOptionUpdateOrderResponse**](../Model/StockOptionUpdateOrderResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## cancelOptionOrder

> \GateApi\Model\StockOptionCancelOrderResponse cancelOptionOrder($order_id)

Cancel an option limit order

Cancel one of the current user's option limit orders by ID. `order_id` is required. Only limit orders can be cancelled; already filled quantities are unaffected. Returns the order ID. Query order details or order history for the final status.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\StockOptionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$order_id = '72057594037983901'; // string | Option order ID as a positive integer string, obtained from order submission or query results.

try {
    $result = $apiInstance->cancelOptionOrder($order_id);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling StockOptionsApi->cancelOptionOrder: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **string**| Option order ID as a positive integer string, obtained from order submission or query results. |

### Return type

[**\GateApi\Model\StockOptionCancelOrderResponse**](../Model/StockOptionCancelOrderResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## queryOptionOrderHistory

> \GateApi\Model\StockOptionOrderHistoryResponse queryOptionOrderHistory($underlying, $symbol, $begin_time, $end_time, $side, $page, $page_size)

List historical option orders

Query the current user's finished option orders with pagination to check orders, fills and fees. `status` includes only 3 (filled), 4 (cancelled) and 5 (rejected). Filter by underlying, contract, side or order creation time. `begin_time` and `end_time` are Unix timestamps in seconds; when both are provided, the start must not be later than the end. Returns total records, total pages and the current page. The default and maximum `page_size` are both 100.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\StockOptionsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$associate_array['underlying'] = 'AAPL'; // string | Option underlying symbol, for example AAPL. Omit to disable underlying filtering. Current orders support only one underlying.
$associate_array['symbol'] = 'AAPL260814P00130000'; // string | Full option contract symbol, for example AAPL260814P00130000. Omit to disable contract filtering.
$associate_array['begin_time'] = 56; // int | Order creation time filter start, as a Unix timestamp in seconds. Omit for no lower bound; must not exceed end_time when both are provided.
$associate_array['end_time'] = 56; // int | Order creation time filter end, as a Unix timestamp in seconds. Omit for no upper bound; must not precede begin_time when both are provided.
$associate_array['side'] = new \GateApi\Model\\GateApi\Model\StockOptionOrderListSide(); // \GateApi\Model\StockOptionOrderListSide | Order side filter. Omit to query both sides. - 1: Sell orders only. - 2: Buy orders only.
$associate_array['page'] = 1; // int | Page number, starting from 1. Defaults to 1 when omitted.
$associate_array['page_size'] = 100; // int | Number of items per page, up to 100. Defaults to 100 when omitted; values above 100 are capped at 100.

try {
    $result = $apiInstance->queryOptionOrderHistory($associate_array);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling StockOptionsApi->queryOptionOrderHistory: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

Note: the input parameter is an associative array with the keys listed as the parameter name below.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **underlying** | **string**| Option underlying symbol, for example AAPL. Omit to disable underlying filtering. Current orders support only one underlying. | [optional]
 **symbol** | **string**| Full option contract symbol, for example AAPL260814P00130000. Omit to disable contract filtering. | [optional]
 **begin_time** | **int**| Order creation time filter start, as a Unix timestamp in seconds. Omit for no lower bound; must not exceed end_time when both are provided. | [optional]
 **end_time** | **int**| Order creation time filter end, as a Unix timestamp in seconds. Omit for no upper bound; must not precede begin_time when both are provided. | [optional]
 **side** | [**\GateApi\Model\StockOptionOrderListSide**](../Model/.md)| Order side filter. Omit to query both sides. - 1: Sell orders only. - 2: Buy orders only. | [optional]
 **page** | **int**| Page number, starting from 1. Defaults to 1 when omitted. | [optional] [default to 1]
 **page_size** | **int**| Number of items per page, up to 100. Defaults to 100 when omitted; values above 100 are capped at 100. | [optional] [default to 100]

### Return type

[**\GateApi\Model\StockOptionOrderHistoryResponse**](../Model/StockOptionOrderHistoryResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


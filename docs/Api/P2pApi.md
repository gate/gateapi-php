# GateApi\P2pApi

All URIs are relative to *https://api.gateio.ws/api/v4*

Method | HTTP request | Description
------------- | ------------- | -------------
[**p2pMerchantAccountGetUserInfo**](P2pApi.md#p2pMerchantAccountGetUserInfo) | **POST** /p2p/merchant/account/get_user_info | Get account information
[**p2pMerchantAccountGetCounterpartyUserInfo**](P2pApi.md#p2pMerchantAccountGetCounterpartyUserInfo) | **POST** /p2p/merchant/account/get_counterparty_user_info | Get counterparty information
[**p2pMerchantAccountGetMyselfPayment**](P2pApi.md#p2pMerchantAccountGetMyselfPayment) | **POST** /p2p/merchant/account/get_myself_payment | Get payment method list
[**p2pMerchantAccountSetMerchantWorkHours**](P2pApi.md#p2pMerchantAccountSetMerchantWorkHours) | **POST** /p2p/merchant/account/set_merchant_work_hours | Set merchant working status and custom working hours
[**p2pMerchantTransactionGetPendingTransactionList**](P2pApi.md#p2pMerchantTransactionGetPendingTransactionList) | **POST** /p2p/merchant/transaction/get_pending_transaction_list | Get pending orders
[**p2pMerchantTransactionGetCompletedTransactionList**](P2pApi.md#p2pMerchantTransactionGetCompletedTransactionList) | **POST** /p2p/merchant/transaction/get_completed_transaction_list | Get all/historical orders
[**p2pMerchantTransactionGetTransactionDetails**](P2pApi.md#p2pMerchantTransactionGetTransactionDetails) | **POST** /p2p/merchant/transaction/get_transaction_details | Query order details
[**p2pMerchantTransactionConfirmPayment**](P2pApi.md#p2pMerchantTransactionConfirmPayment) | **POST** /p2p/merchant/transaction/confirm-payment | Confirm payment
[**p2pMerchantTransactionConfirmReceipt**](P2pApi.md#p2pMerchantTransactionConfirmReceipt) | **POST** /p2p/merchant/transaction/confirm-receipt | Confirm receipt
[**p2pMerchantTransactionCancel**](P2pApi.md#p2pMerchantTransactionCancel) | **POST** /p2p/merchant/transaction/cancel | Cancel order
[**p2pMerchantBooksPlaceBizPushOrder**](P2pApi.md#p2pMerchantBooksPlaceBizPushOrder) | **POST** /p2p/merchant/books/place_biz_push_order | Publish ad order
[**p2pMerchantBooksAdsUpdateStatus**](P2pApi.md#p2pMerchantBooksAdsUpdateStatus) | **POST** /p2p/merchant/books/ads_update_status | Update ad status
[**p2pMerchantBooksAdsDetail**](P2pApi.md#p2pMerchantBooksAdsDetail) | **POST** /p2p/merchant/books/ads_detail | Query ad details
[**p2pMerchantBooksMyAdsList**](P2pApi.md#p2pMerchantBooksMyAdsList) | **POST** /p2p/merchant/books/my_ads_list | Get my ad list
[**p2pMerchantBooksAdsList**](P2pApi.md#p2pMerchantBooksAdsList) | **POST** /p2p/merchant/books/ads_list | Get Advertisement List
[**p2pMerchantChatGetChatsList**](P2pApi.md#p2pMerchantChatGetChatsList) | **POST** /p2p/merchant/chat/get_chats_list | Get chat history
[**p2pMerchantChatSendChatMessage**](P2pApi.md#p2pMerchantChatSendChatMessage) | **POST** /p2p/merchant/chat/send_chat_message | Send text message
[**p2pMerchantChatUploadChatFile**](P2pApi.md#p2pMerchantChatUploadChatFile) | **POST** /p2p/merchant/chat/upload_chat_file | Upload chat file
[**p2pMerchantChatPreUploadChatFile**](P2pApi.md#p2pMerchantChatPreUploadChatFile) | **POST** /p2p/merchant/chat/pre_upload_chat_file | Pre-upload chat file


## p2pMerchantAccountGetUserInfo

> \GateApi\Model\P2pMerchantUserInfoResponse p2pMerchantAccountGetUserInfo()

Get account information

To query the spot account balance, use the Spot API [`GET /spot/accounts`](/apiv4/en/spot/#list-spot-trading-accounts).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\P2pApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->p2pMerchantAccountGetUserInfo();
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling P2pApi->p2pMerchantAccountGetUserInfo: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\GateApi\Model\P2pMerchantUserInfoResponse**](../Model/P2pMerchantUserInfoResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## p2pMerchantAccountGetCounterpartyUserInfo

> \GateApi\Model\P2pCounterpartyUserInfoResponse p2pMerchantAccountGetCounterpartyUserInfo($get_counterparty_user_info_request)

Get counterparty information

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\P2pApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$get_counterparty_user_info_request = new \GateApi\Model\GetCounterpartyUserInfoRequest(); // \GateApi\Model\GetCounterpartyUserInfoRequest | 

try {
    $result = $apiInstance->p2pMerchantAccountGetCounterpartyUserInfo($get_counterparty_user_info_request);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling P2pApi->p2pMerchantAccountGetCounterpartyUserInfo: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **get_counterparty_user_info_request** | [**\GateApi\Model\GetCounterpartyUserInfoRequest**](../Model/GetCounterpartyUserInfoRequest.md)|  |

### Return type

[**\GateApi\Model\P2pCounterpartyUserInfoResponse**](../Model/P2pCounterpartyUserInfoResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## p2pMerchantAccountGetMyselfPayment

> \GateApi\Model\P2pPaymentMethodsResponse p2pMerchantAccountGetMyselfPayment($get_myself_payment_request)

Get payment method list

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\P2pApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$get_myself_payment_request = new \GateApi\Model\GetMyselfPaymentRequest(); // \GateApi\Model\GetMyselfPaymentRequest | 

try {
    $result = $apiInstance->p2pMerchantAccountGetMyselfPayment($get_myself_payment_request);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling P2pApi->p2pMerchantAccountGetMyselfPayment: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **get_myself_payment_request** | [**\GateApi\Model\GetMyselfPaymentRequest**](../Model/GetMyselfPaymentRequest.md)|  | [optional]

### Return type

[**\GateApi\Model\P2pPaymentMethodsResponse**](../Model/P2pPaymentMethodsResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## p2pMerchantAccountSetMerchantWorkHours

> \GateApi\Model\P2pMerchantWorkHoursResponse p2pMerchantAccountSetMerchantWorkHours($set_merchant_work_hours_request)

Set merchant working status and custom working hours

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\P2pApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$set_merchant_work_hours_request = new \GateApi\Model\SetMerchantWorkHoursRequest(); // \GateApi\Model\SetMerchantWorkHoursRequest | 

try {
    $result = $apiInstance->p2pMerchantAccountSetMerchantWorkHours($set_merchant_work_hours_request);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling P2pApi->p2pMerchantAccountSetMerchantWorkHours: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **set_merchant_work_hours_request** | [**\GateApi\Model\SetMerchantWorkHoursRequest**](../Model/SetMerchantWorkHoursRequest.md)|  |

### Return type

[**\GateApi\Model\P2pMerchantWorkHoursResponse**](../Model/P2pMerchantWorkHoursResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## p2pMerchantTransactionGetPendingTransactionList

> \GateApi\Model\P2pTransactionListResponse p2pMerchantTransactionGetPendingTransactionList($get_pending_transaction_list_request)

Get pending orders

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\P2pApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$get_pending_transaction_list_request = new \GateApi\Model\GetPendingTransactionListRequest(); // \GateApi\Model\GetPendingTransactionListRequest | 

try {
    $result = $apiInstance->p2pMerchantTransactionGetPendingTransactionList($get_pending_transaction_list_request);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling P2pApi->p2pMerchantTransactionGetPendingTransactionList: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **get_pending_transaction_list_request** | [**\GateApi\Model\GetPendingTransactionListRequest**](../Model/GetPendingTransactionListRequest.md)|  |

### Return type

[**\GateApi\Model\P2pTransactionListResponse**](../Model/P2pTransactionListResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## p2pMerchantTransactionGetCompletedTransactionList

> \GateApi\Model\P2pTransactionListResponse p2pMerchantTransactionGetCompletedTransactionList($get_completed_transaction_list_request)

Get all/historical orders

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\P2pApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$get_completed_transaction_list_request = new \GateApi\Model\GetCompletedTransactionListRequest(); // \GateApi\Model\GetCompletedTransactionListRequest | 

try {
    $result = $apiInstance->p2pMerchantTransactionGetCompletedTransactionList($get_completed_transaction_list_request);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling P2pApi->p2pMerchantTransactionGetCompletedTransactionList: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **get_completed_transaction_list_request** | [**\GateApi\Model\GetCompletedTransactionListRequest**](../Model/GetCompletedTransactionListRequest.md)|  |

### Return type

[**\GateApi\Model\P2pTransactionListResponse**](../Model/P2pTransactionListResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## p2pMerchantTransactionGetTransactionDetails

> \GateApi\Model\P2pTransactionDetailResponse p2pMerchantTransactionGetTransactionDetails($get_transaction_details_request)

Query order details

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\P2pApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$get_transaction_details_request = new \GateApi\Model\GetTransactionDetailsRequest(); // \GateApi\Model\GetTransactionDetailsRequest | 

try {
    $result = $apiInstance->p2pMerchantTransactionGetTransactionDetails($get_transaction_details_request);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling P2pApi->p2pMerchantTransactionGetTransactionDetails: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **get_transaction_details_request** | [**\GateApi\Model\GetTransactionDetailsRequest**](../Model/GetTransactionDetailsRequest.md)|  |

### Return type

[**\GateApi\Model\P2pTransactionDetailResponse**](../Model/P2pTransactionDetailResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## p2pMerchantTransactionConfirmPayment

> \GateApi\Model\P2pTransactionActionResponse p2pMerchantTransactionConfirmPayment($confirm_payment)

Confirm payment

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\P2pApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$confirm_payment = new \GateApi\Model\ConfirmPayment(); // \GateApi\Model\ConfirmPayment | 

try {
    $result = $apiInstance->p2pMerchantTransactionConfirmPayment($confirm_payment);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling P2pApi->p2pMerchantTransactionConfirmPayment: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **confirm_payment** | [**\GateApi\Model\ConfirmPayment**](../Model/ConfirmPayment.md)|  |

### Return type

[**\GateApi\Model\P2pTransactionActionResponse**](../Model/P2pTransactionActionResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## p2pMerchantTransactionConfirmReceipt

> \GateApi\Model\P2pTransactionActionResponse p2pMerchantTransactionConfirmReceipt($confirm_receipt)

Confirm receipt

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\P2pApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$confirm_receipt = new \GateApi\Model\ConfirmReceipt(); // \GateApi\Model\ConfirmReceipt | 

try {
    $result = $apiInstance->p2pMerchantTransactionConfirmReceipt($confirm_receipt);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling P2pApi->p2pMerchantTransactionConfirmReceipt: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **confirm_receipt** | [**\GateApi\Model\ConfirmReceipt**](../Model/ConfirmReceipt.md)|  |

### Return type

[**\GateApi\Model\P2pTransactionActionResponse**](../Model/P2pTransactionActionResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## p2pMerchantTransactionCancel

> \GateApi\Model\P2pTransactionActionResponse p2pMerchantTransactionCancel($cancel_order)

Cancel order

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\P2pApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$cancel_order = new \GateApi\Model\CancelOrder(); // \GateApi\Model\CancelOrder | 

try {
    $result = $apiInstance->p2pMerchantTransactionCancel($cancel_order);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling P2pApi->p2pMerchantTransactionCancel: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **cancel_order** | [**\GateApi\Model\CancelOrder**](../Model/CancelOrder.md)|  |

### Return type

[**\GateApi\Model\P2pTransactionActionResponse**](../Model/P2pTransactionActionResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## p2pMerchantBooksPlaceBizPushOrder

> \GateApi\Model\P2pMerchantBooksPlaceBizPushOrderResponse p2pMerchantBooksPlaceBizPushOrder($place_biz_push_order)

Publish ad order

When publishing or editing an advertisement, trade_tips and auto_reply go through off-platform traffic diversion risk control; when hit, the advertisement is not saved, and code 70305102 with data.risk_event is returned.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\P2pApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$place_biz_push_order = new \GateApi\Model\PlaceBizPushOrder(); // \GateApi\Model\PlaceBizPushOrder | 

try {
    $result = $apiInstance->p2pMerchantBooksPlaceBizPushOrder($place_biz_push_order);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling P2pApi->p2pMerchantBooksPlaceBizPushOrder: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **place_biz_push_order** | [**\GateApi\Model\PlaceBizPushOrder**](../Model/PlaceBizPushOrder.md)|  |

### Return type

[**\GateApi\Model\P2pMerchantBooksPlaceBizPushOrderResponse**](../Model/P2pMerchantBooksPlaceBizPushOrderResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## p2pMerchantBooksAdsUpdateStatus

> \GateApi\Model\P2pAdsUpdateStatusResponse p2pMerchantBooksAdsUpdateStatus($ads_update_status)

Update ad status

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\P2pApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$ads_update_status = new \GateApi\Model\AdsUpdateStatus(); // \GateApi\Model\AdsUpdateStatus | 

try {
    $result = $apiInstance->p2pMerchantBooksAdsUpdateStatus($ads_update_status);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling P2pApi->p2pMerchantBooksAdsUpdateStatus: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ads_update_status** | [**\GateApi\Model\AdsUpdateStatus**](../Model/AdsUpdateStatus.md)|  |

### Return type

[**\GateApi\Model\P2pAdsUpdateStatusResponse**](../Model/P2pAdsUpdateStatusResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## p2pMerchantBooksAdsDetail

> \GateApi\Model\P2pAdDetailResponse p2pMerchantBooksAdsDetail($ads_detail_request)

Query ad details

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\P2pApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$ads_detail_request = new \GateApi\Model\AdsDetailRequest(); // \GateApi\Model\AdsDetailRequest | 

try {
    $result = $apiInstance->p2pMerchantBooksAdsDetail($ads_detail_request);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling P2pApi->p2pMerchantBooksAdsDetail: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ads_detail_request** | [**\GateApi\Model\AdsDetailRequest**](../Model/AdsDetailRequest.md)|  |

### Return type

[**\GateApi\Model\P2pAdDetailResponse**](../Model/P2pAdDetailResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## p2pMerchantBooksMyAdsList

> \GateApi\Model\P2pMyAdsListResponse p2pMerchantBooksMyAdsList($my_ads_list_request)

Get my ad list

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\P2pApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$my_ads_list_request = new \GateApi\Model\MyAdsListRequest(); // \GateApi\Model\MyAdsListRequest | 

try {
    $result = $apiInstance->p2pMerchantBooksMyAdsList($my_ads_list_request);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling P2pApi->p2pMerchantBooksMyAdsList: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **my_ads_list_request** | [**\GateApi\Model\MyAdsListRequest**](../Model/MyAdsListRequest.md)|  | [optional]

### Return type

[**\GateApi\Model\P2pMyAdsListResponse**](../Model/P2pMyAdsListResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## p2pMerchantBooksAdsList

> \GateApi\Model\P2pAdsListResponse p2pMerchantBooksAdsList($ads_list_request)

Get Advertisement List

Project-Id-Version: GateApiTools 1.0.0 Report-Msgid-Bugs-To: EMAIL@ADDRESS POT-Creation-Date: 2025-11-12 18:14+0800 PO-Revision-Date: 2019-01-02 17:30+0800 Last-Translator: FULL NAME <EMAIL@ADDRESS> Language: en Language-Team: en <L@li.org> Plural-Forms: nplurals=2; plural=(n !=1) MIME-Version: 1.0 Content-Type: text/plain; charset=utf-8 Content-Transfer-Encoding: 8bit Generated-By: Babel 2.8.0

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\P2pApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$ads_list_request = new \GateApi\Model\AdsListRequest(); // \GateApi\Model\AdsListRequest | 

try {
    $result = $apiInstance->p2pMerchantBooksAdsList($ads_list_request);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling P2pApi->p2pMerchantBooksAdsList: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ads_list_request** | [**\GateApi\Model\AdsListRequest**](../Model/AdsListRequest.md)|  |

### Return type

[**\GateApi\Model\P2pAdsListResponse**](../Model/P2pAdsListResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## p2pMerchantChatGetChatsList

> \GateApi\Model\P2pChatListResponse p2pMerchantChatGetChatsList($get_chats_list_request)

Get chat history

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\P2pApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$get_chats_list_request = new \GateApi\Model\GetChatsListRequest(); // \GateApi\Model\GetChatsListRequest | 

try {
    $result = $apiInstance->p2pMerchantChatGetChatsList($get_chats_list_request);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling P2pApi->p2pMerchantChatGetChatsList: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **get_chats_list_request** | [**\GateApi\Model\GetChatsListRequest**](../Model/GetChatsListRequest.md)|  |

### Return type

[**\GateApi\Model\P2pChatListResponse**](../Model/P2pChatListResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## p2pMerchantChatSendChatMessage

> \GateApi\Model\P2pSendChatMessageResponse p2pMerchantChatSendChatMessage($send_chat_message_request)

Send text message

Text messages go through off-platform traffic diversion risk control. When hit, the API still returns code 0, and data contains risk_type=1 and toast_msg.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\P2pApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$send_chat_message_request = new \GateApi\Model\SendChatMessageRequest(); // \GateApi\Model\SendChatMessageRequest | 

try {
    $result = $apiInstance->p2pMerchantChatSendChatMessage($send_chat_message_request);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling P2pApi->p2pMerchantChatSendChatMessage: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **send_chat_message_request** | [**\GateApi\Model\SendChatMessageRequest**](../Model/SendChatMessageRequest.md)|  |

### Return type

[**\GateApi\Model\P2pSendChatMessageResponse**](../Model/P2pSendChatMessageResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## p2pMerchantChatUploadChatFile

> \GateApi\Model\P2pUploadChatFileResponse p2pMerchantChatUploadChatFile($upload_chat_file)

Upload chat file

This endpoint is deprecated. Use [Pre-upload chat file](#pre-upload-chat-file) to obtain credentials for direct S3 uploads.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\P2pApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$upload_chat_file = new \GateApi\Model\UploadChatFile(); // \GateApi\Model\UploadChatFile | 

try {
    $result = $apiInstance->p2pMerchantChatUploadChatFile($upload_chat_file);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling P2pApi->p2pMerchantChatUploadChatFile: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **upload_chat_file** | [**\GateApi\Model\UploadChatFile**](../Model/UploadChatFile.md)|  |

### Return type

[**\GateApi\Model\P2pUploadChatFileResponse**](../Model/P2pUploadChatFileResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## p2pMerchantChatPreUploadChatFile

> \GateApi\Model\P2pPreUploadChatFileResponse p2pMerchantChatPreUploadChatFile($pre_upload_chat_file_request)

Pre-upload chat file

Get credentials for a direct S3 upload of a chat file. Credentials expire after 45 minutes. The maximum file size is 100 MiB.  Upload the file using the returned url and fields, placing the file field last in the form. After S3 returns HTTP 204, call [send_chat_message](#send-text-message) with type=1 and the returned file_key as message.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\P2pApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$pre_upload_chat_file_request = new \GateApi\Model\PreUploadChatFileRequest(); // \GateApi\Model\PreUploadChatFileRequest | 

try {
    $result = $apiInstance->p2pMerchantChatPreUploadChatFile($pre_upload_chat_file_request);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling P2pApi->p2pMerchantChatPreUploadChatFile: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pre_upload_chat_file_request** | [**\GateApi\Model\PreUploadChatFileRequest**](../Model/PreUploadChatFileRequest.md)|  |

### Return type

[**\GateApi\Model\P2pPreUploadChatFileResponse**](../Model/P2pPreUploadChatFileResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


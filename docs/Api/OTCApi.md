# GateApi\OTCApi

All URIs are relative to *https://api.gateio.ws/api/v4*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createOtcQuote**](OTCApi.md#createOtcQuote) | **POST** /otc/quote | Fiat and stablecoin quote
[**createOtcOrder**](OTCApi.md#createOtcOrder) | **POST** /otc/order/create | Create fiat order
[**createStableCoinOrder**](OTCApi.md#createStableCoinOrder) | **POST** /otc/stable_coin/order/create | Create stablecoin order
[**getBankListInnerPath**](OTCApi.md#getBankListInnerPath) | **GET** /otc/bank/list | Get user bank card list
[**createOtcBank**](OTCApi.md#createOtcBank) | **POST** /otc/bank/create | Create bank card
[**deleteOtcBank**](OTCApi.md#deleteOtcBank) | **POST** /otc/bank/delete | Delete bank card
[**setDefaultOtcBank**](OTCApi.md#setDefaultOtcBank) | **POST** /otc/bank/set_default | Set default bank card
[**getOtcBankSupplementChecklist**](OTCApi.md#getOtcBankSupplementChecklist) | **GET** /otc/bank/bank_supplement_checklist | Query the checklist of materials to supplement for a bank card
[**submitOtcBankPersonalSupplement**](OTCApi.md#submitOtcBankPersonalSupplement) | **POST** /otc/bank/personal/bank_supplement | Submit Bank Card Supplement Materials (Personal)
[**submitOtcBankEnterpriseSupplement**](OTCApi.md#submitOtcBankEnterpriseSupplement) | **POST** /otc/bank/enterprise/bank_supplement | Submit Bank Card Supplement Materials (Enterprise)
[**getOtcBankRequirements**](OTCApi.md#getOtcBankRequirements) | **GET** /otc/bank/requirements | Query bank compliance requirements and quota
[**getOtcBankDetail**](OTCApi.md#getOtcBankDetail) | **GET** /otc/bank/detail | Query bank details and categorized materials
[**getOtcBankSupplementSummary**](OTCApi.md#getOtcBankSupplementSummary) | **GET** /otc/bank/supplement_summary | Query pending bank supplementation
[**submitOtcBankComplianceSupplement**](OTCApi.md#submitOtcBankComplianceSupplement) | **POST** /otc/bank/supplement | Submit bank compliance supplementation
[**resubmitOtcBank**](OTCApi.md#resubmitOtcBank) | **POST** /otc/bank/resubmit | Resubmit a rejected bank application
[**createOtcUploadPreUpload**](OTCApi.md#createOtcUploadPreUpload) | **POST** /otc/upload/pre_upload | Pre-upload file (temporary bucket)
[**markOtcOrderPaid**](OTCApi.md#markOtcOrderPaid) | **POST** /otc/order/paid | Mark fiat order as paid (deposit confirmation)
[**cancelOtcOrder**](OTCApi.md#cancelOtcOrder) | **POST** /otc/order/cancel | Fiat order cancellation
[**listOtcOrders**](OTCApi.md#listOtcOrders) | **GET** /otc/order/list | Fiat order list
[**listStableCoinOrders**](OTCApi.md#listStableCoinOrders) | **GET** /otc/stable_coin/order/list | Stablecoin order list
[**getStableCoinOrderDetail**](OTCApi.md#getStableCoinOrderDetail) | **GET** /otc/stable_coin/order/detail | Stablecoin order details
[**getOtcOrderDetail**](OTCApi.md#getOtcOrderDetail) | **GET** /otc/order/detail | Fiat order details


## createOtcQuote

> \GateApi\Model\OtcQuoteResponse createOtcQuote($otc_quote_request)

Fiat and stablecoin quote

Get a fiat or stablecoin quote. Supports PAY and GET. When Global compliance is enabled, a fiat quote checks the bank account only if create_quote_token=1 and the settlement method requires a bank account. If bank_id is omitted or set to 0, the server may check the default bank account it selects.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\OTCApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$otc_quote_request = new \GateApi\Model\OtcQuoteRequest(); // \GateApi\Model\OtcQuoteRequest | 

try {
    $result = $apiInstance->createOtcQuote($otc_quote_request);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling OTCApi->createOtcQuote: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **otc_quote_request** | [**\GateApi\Model\OtcQuoteRequest**](../Model/OtcQuoteRequest.md)|  |

### Return type

[**\GateApi\Model\OtcQuoteResponse**](../Model/OtcQuoteResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## createOtcOrder

> \GateApi\Model\OtcOrderCreateResponse createOtcOrder(new \GateApi\Model\OtcOrderRequest(["type" => "BUY", "side" => "FIAT", "crypto_currency" => "USDT", "fiat_currency" => "USD", "crypto_amount" => "299700", "fiat_amount" => "300000", "bank_id" => "2", "quote_token" => "YOUR_QUOTE_TOKEN", "merchant_order_id" => "FIAT-265"]))

Create fiat order

Create a fiat order. Use BUY for deposits and SELL for withdrawals. The optional `merchant_order_id` is case-sensitive and unique per user within each order category. Fiat and stablecoin orders can use the same ID. Omit the field to use the existing order flow. An empty value or an invalid character returns `10010400`. After a network timeout, look up the order by merchant order ID or retry with the same ID and identical parameters, including the original `quote_token` and amount strings. If the order already exists, the retry returns the original creation `data`. Query the order details for its current status. Code `71100049` means that processing is in progress or the request rate is too high. Check again later. If FX confirmation times out, look up the order using the original ID. Do not place another order with a new ID while the outcome is unknown. Reusing an ID with different parameters in the same order category returns `71100051`. Bank eligibility is checked again when required. If the account has been replaced and the bank details are unchanged, you can still use the previous ID. Otherwise, select the account again and request a new quote.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\OTCApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->createOtcOrder(new \GateApi\Model\OtcOrderRequest(["type" => "BUY", "side" => "FIAT", "crypto_currency" => "USDT", "fiat_currency" => "USD", "crypto_amount" => "299700", "fiat_amount" => "300000", "bank_id" => "2", "quote_token" => "YOUR_QUOTE_TOKEN", "merchant_order_id" => "FIAT-265"]));
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling OTCApi->createOtcOrder: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **otc_order_request** | [**\GateApi\Model\OtcOrderRequest**](../Model/OtcOrderRequest.md)|  |

### Return type

[**\GateApi\Model\OtcOrderCreateResponse**](../Model/OtcOrderCreateResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## createStableCoinOrder

> \GateApi\Model\OtcStableCoinOrderCreateResponse createStableCoinOrder(new \GateApi\Model\OtcStableCoinOrderRequest(["pay_coin" => "USDT", "get_coin" => "USDC", "pay_amount" => "1000", "get_amount" => "999", "side" => "PAY", "quote_token" => "YOUR_QUOTE_TOKEN", "merchant_order_id" => "SC-82"]))

Create stablecoin order

Create a stablecoin order. All request body fields except `promotion_code` and `merchant_order_id` are required. The optional `merchant_order_id` is case-sensitive and unique per user within each order category. Fiat and stablecoin orders can use the same ID. Omit the field to use the existing order flow. An empty value or an invalid character returns `10010400`. After a network timeout, look up the order by merchant order ID or retry with the same ID and identical parameters, including the original `quote_token` and amount strings. If the order already exists, the retry returns the original creation `data`. Query the order details for its current status. Code `71100049` means that processing is in progress or the request rate is too high. Check again later. Do not place another order with a new ID while the outcome is unknown. Reusing an ID with different parameters in the same order category returns `71100051`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\OTCApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->createStableCoinOrder(new \GateApi\Model\OtcStableCoinOrderRequest(["pay_coin" => "USDT", "get_coin" => "USDC", "pay_amount" => "1000", "get_amount" => "999", "side" => "PAY", "quote_token" => "YOUR_QUOTE_TOKEN", "merchant_order_id" => "SC-82"]));
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling OTCApi->createStableCoinOrder: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **otc_stable_coin_order_request** | [**\GateApi\Model\OtcStableCoinOrderRequest**](../Model/OtcStableCoinOrderRequest.md)|  |

### Return type

[**\GateApi\Model\OtcStableCoinOrderCreateResponse**](../Model/OtcStableCoinOrderCreateResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## getBankListInnerPath

> \GateApi\Model\OtcBankListResponse getBankListInnerPath(["iban" => "GB82 WEST 12345698765432", "bank_name" => "example"])

Get user bank card list

List the bank cards you can select when placing an order. The list includes review status, available actions and limits. Query the bank account details to view attachments. Filter by full IBAN or bank name. If you specify both, a card must match both filters. Blank values are ignored. If no cards match, `data.lists` is an empty array. Use `is_same_name_account` to filter by whether the account holder name matches. **Default card**: The `is_default` field identifies the default card (1). No separate call to the deprecated default card endpoint is needed.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\OTCApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getBankListInnerPath(["iban" => "GB82 WEST 12345698765432", "bank_name" => "example"]);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling OTCApi->getBankListInnerPath: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

Note: the input parameter is an associative array with the keys listed as the parameter name below.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **iban** | **string**| Full IBAN, up to 128 bytes. Matching ignores whitespace and case. | [optional]
 **bank_name** | **string**| Bank name substring, up to 255 characters. Matching ignores case and leading or trailing whitespace. | [optional]
 **is_same_name_account** | **int**| 0&#x3D;non-same-name only; 1&#x3D;same-name only; omitted&#x3D;all. | [optional]

### Return type

[**\GateApi\Model\OtcBankListResponse**](../Model/OtcBankListResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## createOtcBank

> \GateApi\Model\OtcBankCreateResponse createOtcBank($bank_account_name, $bank_name, $bank_country, $bank_address, $iban, $swift, $remittance_line_number, $agent_bank_name, $agent_bank_swift, $documentation_file, $documentation_file_key, $file_type, $request_id, $material_schema_version, $bank_materials, $binding_reason, $withdrawal_relationship, $agreement_version, $agreement_accepted)

Create bank card

Same-name accounts require proof of account opening and statements for the last three months. API linking requires no proof of address or liveness check. Omit agreement fields when the placeholder requires no confirmation.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\OTCApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$bank_account_name = 'bank_account_name_example'; // string | Bank account holder name in plain UTF-8.
$bank_name = 'bank_name_example'; // string | 
$bank_country = 'bank_country_example'; // string | 
$bank_address = 'bank_address_example'; // string | 
$iban = 'iban_example'; // string | 
$swift = 'swift_example'; // string | 
$remittance_line_number = 'remittance_line_number_example'; // string | 
$agent_bank_name = 'agent_bank_name_example'; // string | 
$agent_bank_swift = 'agent_bank_swift_example'; // string | 
$documentation_file = 'documentation_file_example'; // string | Multipart direct upload; mutually exclusive with documentation_file_key
$documentation_file_key = 'documentation_file_key_example'; // string | Pre-upload mode; file_key returned by pre_upload (plaintext or base64 accepted)
$file_type = 'file_type_example'; // string | Required when using documentation_file_key; plaintext MIME or its base64
$request_id = 'request_id_example'; // string | Action idempotency key. The same key and payload replay the original result; a changed payload conflicts.
$material_schema_version = 56; // int | 2=categorized material schema.
$bank_materials = 'bank_materials_example'; // string | JSON object text containing categorized key/file_type references. An empty object does not clear all categories.
$binding_reason = 'binding_reason_example'; // string | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason.
$withdrawal_relationship = 'withdrawal_relationship_example'; // string | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship.
$agreement_version = 'agreement_version_example'; // string | Send agreement.version only when requires_confirmation=true.
$agreement_accepted = True; // bool | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field.

try {
    $result = $apiInstance->createOtcBank($bank_account_name, $bank_name, $bank_country, $bank_address, $iban, $swift, $remittance_line_number, $agent_bank_name, $agent_bank_swift, $documentation_file, $documentation_file_key, $file_type, $request_id, $material_schema_version, $bank_materials, $binding_reason, $withdrawal_relationship, $agreement_version, $agreement_accepted);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling OTCApi->createOtcBank: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bank_account_name** | **string**| Bank account holder name in plain UTF-8. |
 **bank_name** | **string**|  |
 **bank_country** | **string**|  |
 **bank_address** | **string**|  |
 **iban** | **string**|  |
 **swift** | **string**|  |
 **remittance_line_number** | **string**|  | [optional]
 **agent_bank_name** | **string**|  | [optional]
 **agent_bank_swift** | **string**|  | [optional]
 **documentation_file** | **string**| Multipart direct upload; mutually exclusive with documentation_file_key | [optional]
 **documentation_file_key** | **string**| Pre-upload mode; file_key returned by pre_upload (plaintext or base64 accepted) | [optional]
 **file_type** | **string**| Required when using documentation_file_key; plaintext MIME or its base64 | [optional]
 **request_id** | **string**| Action idempotency key. The same key and payload replay the original result; a changed payload conflicts. | [optional]
 **material_schema_version** | **int**| 2&#x3D;categorized material schema. | [optional]
 **bank_materials** | **string**| JSON object text containing categorized key/file_type references. An empty object does not clear all categories. | [optional]
 **binding_reason** | **string**| Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason. | [optional]
 **withdrawal_relationship** | **string**| Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship. | [optional]
 **agreement_version** | **string**| Send agreement.version only when requires_confirmation&#x3D;true. | [optional]
 **agreement_accepted** | **bool**| Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field. | [optional]

### Return type

[**\GateApi\Model\OtcBankCreateResponse**](../Model/OtcBankCreateResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: multipart/form-data
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## deleteOtcBank

> \GateApi\Model\OtcActionResponse deleteOtcBank($otc_bank_id_request)

Delete bank card

Delete a bank account when permitted, including the default account.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\OTCApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$otc_bank_id_request = new \GateApi\Model\OtcBankIdRequest(); // \GateApi\Model\OtcBankIdRequest | 

try {
    $result = $apiInstance->deleteOtcBank($otc_bank_id_request);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling OTCApi->deleteOtcBank: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **otc_bank_id_request** | [**\GateApi\Model\OtcBankIdRequest**](../Model/OtcBankIdRequest.md)|  |

### Return type

[**\GateApi\Model\OtcActionResponse**](../Model/OtcActionResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## setDefaultOtcBank

> \GateApi\Model\OtcActionResponse setDefaultOtcBank($otc_bank_id_request)

Set default bank card

Set a bank account as the default if allowed_actions includes set_default.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\OTCApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$otc_bank_id_request = new \GateApi\Model\OtcBankIdRequest(); // \GateApi\Model\OtcBankIdRequest | 

try {
    $result = $apiInstance->setDefaultOtcBank($otc_bank_id_request);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling OTCApi->setDefaultOtcBank: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **otc_bank_id_request** | [**\GateApi\Model\OtcBankIdRequest**](../Model/OtcBankIdRequest.md)|  |

### Return type

[**\GateApi\Model\OtcActionResponse**](../Model/OtcActionResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## getOtcBankSupplementChecklist

> \GateApi\Model\OtcBankSupplementChecklistResponse getOtcBankSupplementChecklist($bank_id, $supplement_type)

Query the checklist of materials to supplement for a bank card

Get the required documents by original bank_id. Use user_type to select the personal or enterprise endpoint.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\OTCApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$associate_array['bank_id'] = 'bank_id_example'; // string | ID of the original bank account, from the id field in the bank account list.
$associate_array['supplement_type'] = 'supplement_type_example'; // string | 

try {
    $result = $apiInstance->getOtcBankSupplementChecklist($associate_array);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling OTCApi->getOtcBankSupplementChecklist: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

Note: the input parameter is an associative array with the keys listed as the parameter name below.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bank_id** | **string**| ID of the original bank account, from the id field in the bank account list. |
 **supplement_type** | **string**|  | [optional]

### Return type

[**\GateApi\Model\OtcBankSupplementChecklistResponse**](../Model/OtcBankSupplementChecklistResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## submitOtcBankPersonalSupplement

> \GateApi\Model\OtcActionResponse submitOtcBankPersonalSupplement($bank_id, $id_document_front, $id_document_back, $address_proof, $relationship_proof, $supplement_type, $request_id, $material_schema_version, $binding_reason, $withdrawal_relationship, $agreement_version, $agreement_accepted, $bank_materials)

Submit Bank Card Supplement Materials (Personal)

Submit documents for a personal bank account as listed in the checklist. Use relationship_proof for ordinary requests and bank_materials for compliance supplements.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\OTCApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$bank_id = 'bank_id_example'; // string | 
$id_document_front = 'id_document_front_example'; // string | ID document front-side file content (multipart file field, binary/Base64)
$id_document_back = 'id_document_back_example'; // string | ID document back-side file content (multipart file field, binary/Base64)
$address_proof = 'address_proof_example'; // string | Proof-of-address file content (multipart file field, binary/Base64)
$relationship_proof = 'relationship_proof_example'; // string | Optional. JSON string of relationship_proof.
$supplement_type = 'supplement_type_example'; // string | material_supplement: ordinary material supplement; compliance_supplement: compliance supplement for an existing bank. Omission defaults to ordinary supplementation, but server-side supplement source 1 or 2 selects the compliance flow automatically.
$request_id = 'request_id_example'; // string | Supply an explicit idempotency key of 1–64 characters. If omitted, the server generates an identifier for this action only; retries across requests are not guaranteed to replay.
$material_schema_version = 56; // int | 2=categorized material schema.
$binding_reason = 'binding_reason_example'; // string | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason.
$withdrawal_relationship = 'withdrawal_relationship_example'; // string | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship.
$agreement_version = 'agreement_version_example'; // string | Send agreement.version only when requires_confirmation=true.
$agreement_accepted = True; // bool | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field.
$bank_materials = 'bank_materials_example'; // string | JSON object string for categorized compliance evidence; categories, file references and empty arrays follow OtcBankMaterials.

try {
    $result = $apiInstance->submitOtcBankPersonalSupplement($bank_id, $id_document_front, $id_document_back, $address_proof, $relationship_proof, $supplement_type, $request_id, $material_schema_version, $binding_reason, $withdrawal_relationship, $agreement_version, $agreement_accepted, $bank_materials);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling OTCApi->submitOtcBankPersonalSupplement: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bank_id** | **string**|  |
 **id_document_front** | **string**| ID document front-side file content (multipart file field, binary/Base64) | [optional]
 **id_document_back** | **string**| ID document back-side file content (multipart file field, binary/Base64) | [optional]
 **address_proof** | **string**| Proof-of-address file content (multipart file field, binary/Base64) | [optional]
 **relationship_proof** | **string**| Optional. JSON string of relationship_proof. | [optional]
 **supplement_type** | **string**| material_supplement: ordinary material supplement; compliance_supplement: compliance supplement for an existing bank. Omission defaults to ordinary supplementation, but server-side supplement source 1 or 2 selects the compliance flow automatically. | [optional]
 **request_id** | **string**| Supply an explicit idempotency key of 1–64 characters. If omitted, the server generates an identifier for this action only; retries across requests are not guaranteed to replay. | [optional]
 **material_schema_version** | **int**| 2&#x3D;categorized material schema. | [optional]
 **binding_reason** | **string**| Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason. | [optional]
 **withdrawal_relationship** | **string**| Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship. | [optional]
 **agreement_version** | **string**| Send agreement.version only when requires_confirmation&#x3D;true. | [optional]
 **agreement_accepted** | **bool**| Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field. | [optional]
 **bank_materials** | **string**| JSON object string for categorized compliance evidence; categories, file references and empty arrays follow OtcBankMaterials. | [optional]

### Return type

[**\GateApi\Model\OtcActionResponse**](../Model/OtcActionResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: multipart/form-data
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## submitOtcBankEnterpriseSupplement

> \GateApi\Model\OtcActionResponse submitOtcBankEnterpriseSupplement($bank_id, $uid, $certificate, $share_holders, $passport, $share_holding_structure, $funds_statement, $additional, $relationship_proof, $supplement_type, $request_id, $material_schema_version, $binding_reason, $withdrawal_relationship, $agreement_version, $agreement_accepted, $bank_materials)

Submit Bank Card Supplement Materials (Enterprise)

Submit documents for an enterprise bank account as listed in the checklist. Use relationship_proof for ordinary requests and bank_materials for compliance supplements.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\OTCApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$bank_id = 'bank_id_example'; // string | 
$uid = 'uid_example'; // string | 
$certificate = 'certificate_example'; // string | Business license / registration certificate file content (multipart file field, binary/Base64)
$share_holders = 'share_holders_example'; // string | Register of shareholders file content (multipart file field, binary/Base64)
$passport = 'passport_example'; // string | Legal representative / shareholder passport file content (multipart file field, binary/Base64)
$share_holding_structure = 'share_holding_structure_example'; // string | Ownership structure chart file content (multipart file field, binary/Base64)
$funds_statement = 'funds_statement_example'; // string | Proof-of-funds file content (multipart file field, binary/Base64, optional)
$additional = 'additional_example'; // string | Other supplementary material file content (multipart file field, binary/Base64, optional)
$relationship_proof = 'relationship_proof_example'; // string | Optional. JSON string of relationship_proof.
$supplement_type = 'supplement_type_example'; // string | material_supplement: ordinary material supplement; compliance_supplement: compliance supplement for an existing bank. Omission defaults to ordinary supplementation, but server-side supplement source 1 or 2 selects the compliance flow automatically.
$request_id = 'request_id_example'; // string | Supply an explicit idempotency key of 1–64 characters. If omitted, the server generates an identifier for this action only; retries across requests are not guaranteed to replay.
$material_schema_version = 56; // int | 2=categorized material schema.
$binding_reason = 'binding_reason_example'; // string | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason.
$withdrawal_relationship = 'withdrawal_relationship_example'; // string | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship.
$agreement_version = 'agreement_version_example'; // string | Send agreement.version only when requires_confirmation=true.
$agreement_accepted = True; // bool | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field.
$bank_materials = 'bank_materials_example'; // string | JSON object string for categorized compliance evidence; categories, file references and empty arrays follow OtcBankMaterials.

try {
    $result = $apiInstance->submitOtcBankEnterpriseSupplement($bank_id, $uid, $certificate, $share_holders, $passport, $share_holding_structure, $funds_statement, $additional, $relationship_proof, $supplement_type, $request_id, $material_schema_version, $binding_reason, $withdrawal_relationship, $agreement_version, $agreement_accepted, $bank_materials);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling OTCApi->submitOtcBankEnterpriseSupplement: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bank_id** | **string**|  |
 **uid** | **string**|  | [optional]
 **certificate** | **string**| Business license / registration certificate file content (multipart file field, binary/Base64) | [optional]
 **share_holders** | **string**| Register of shareholders file content (multipart file field, binary/Base64) | [optional]
 **passport** | **string**| Legal representative / shareholder passport file content (multipart file field, binary/Base64) | [optional]
 **share_holding_structure** | **string**| Ownership structure chart file content (multipart file field, binary/Base64) | [optional]
 **funds_statement** | **string**| Proof-of-funds file content (multipart file field, binary/Base64, optional) | [optional]
 **additional** | **string**| Other supplementary material file content (multipart file field, binary/Base64, optional) | [optional]
 **relationship_proof** | **string**| Optional. JSON string of relationship_proof. | [optional]
 **supplement_type** | **string**| material_supplement: ordinary material supplement; compliance_supplement: compliance supplement for an existing bank. Omission defaults to ordinary supplementation, but server-side supplement source 1 or 2 selects the compliance flow automatically. | [optional]
 **request_id** | **string**| Supply an explicit idempotency key of 1–64 characters. If omitted, the server generates an identifier for this action only; retries across requests are not guaranteed to replay. | [optional]
 **material_schema_version** | **int**| 2&#x3D;categorized material schema. | [optional]
 **binding_reason** | **string**| Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason. | [optional]
 **withdrawal_relationship** | **string**| Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship. | [optional]
 **agreement_version** | **string**| Send agreement.version only when requires_confirmation&#x3D;true. | [optional]
 **agreement_accepted** | **bool**| Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field. | [optional]
 **bank_materials** | **string**| JSON object string for categorized compliance evidence; categories, file references and empty arrays follow OtcBankMaterials. | [optional]

### Return type

[**\GateApi\Model\OtcActionResponse**](../Model/OtcActionResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: multipart/form-data
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## getOtcBankRequirements

> \GateApi\Model\OtcBankRequirementsResponse getOtcBankRequirements($bank_id, $bank_account_name)

Query bank compliance requirements and quota

When adding a bank account, first call this endpoint without parameters to check your quota. An empty data.items array at this step does not mean that no documents are required. Then pass the account holder name in plain UTF-8 text as bank_account_name to retrieve the required documents and agreement. To supplement an existing account, pass its bank_id to retrieve the documents already on file.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\OTCApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$associate_array['bank_id'] = '1001'; // string | Omit this parameter when adding a bank account. To submit additional documents, pass the ID of the original bank account.
$associate_array['bank_account_name'] = 'bank_account_name_example'; // string | Account holder name in plain UTF-8 text. Omit it to check only the quota for new accounts. To change the name when resubmitting a rejected application, pass the new name together with bank_id.

try {
    $result = $apiInstance->getOtcBankRequirements($associate_array);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling OTCApi->getOtcBankRequirements: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

Note: the input parameter is an associative array with the keys listed as the parameter name below.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bank_id** | **string**| Omit this parameter when adding a bank account. To submit additional documents, pass the ID of the original bank account. | [optional]
 **bank_account_name** | **string**| Account holder name in plain UTF-8 text. Omit it to check only the quota for new accounts. To change the name when resubmitting a rejected application, pass the new name together with bank_id. | [optional]

### Return type

[**\GateApi\Model\OtcBankRequirementsResponse**](../Model/OtcBankRequirementsResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## getOtcBankDetail

> \GateApi\Model\OtcBankDetailResponse getOtcBankDetail($bank_id)

Query bank details and categorized materials

Get bank details and documents by category. Account fields are returned directly in data.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\OTCApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$bank_id = '1001'; // string | ID of the bank account to retrieve, from the id field in the bank account list.

try {
    $result = $apiInstance->getOtcBankDetail($bank_id);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling OTCApi->getOtcBankDetail: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **bank_id** | **string**| ID of the bank account to retrieve, from the id field in the bank account list. |

### Return type

[**\GateApi\Model\OtcBankDetailResponse**](../Model/OtcBankDetailResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## getOtcBankSupplementSummary

> \GateApi\Model\OtcBankSupplementSummaryResponse getOtcBankSupplementSummary()

Query pending bank supplementation

Get the count and deadline for bank accounts awaiting additional information from the user. Applications under review are excluded. Read data.has_pending only when code=0. A value of false means no records currently require additional information.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\OTCApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getOtcBankSupplementSummary();
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling OTCApi->getOtcBankSupplementSummary: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\GateApi\Model\OtcBankSupplementSummaryResponse**](../Model/OtcBankSupplementSummaryResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## submitOtcBankComplianceSupplement

> \GateApi\Model\OtcBankMutationResponse submitOtcBankComplianceSupplement($otc_bank_supplement_request)

Submit bank compliance supplementation

Pass the original bank account ID as original_bank_id to submit supporting documents and explanations. You cannot change the bank details. The new account replaces the original one after both compliance and channel approval.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\OTCApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$otc_bank_supplement_request = new \GateApi\Model\OtcBankSupplementRequest(); // \GateApi\Model\OtcBankSupplementRequest | 

try {
    $result = $apiInstance->submitOtcBankComplianceSupplement($otc_bank_supplement_request);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling OTCApi->submitOtcBankComplianceSupplement: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **otc_bank_supplement_request** | [**\GateApi\Model\OtcBankSupplementRequest**](../Model/OtcBankSupplementRequest.md)|  |

### Return type

[**\GateApi\Model\OtcBankMutationResponse**](../Model/OtcBankMutationResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## resubmitOtcBank

> \GateApi\Model\OtcBankMutationResponse resubmitOtcBank($otc_bank_resubmit_request)

Resubmit a rejected bank application

Pass the bank_id of the rejected application and the latest review_version. If a request for additional documents was rejected, use the ID of that rejected submission. Omit iban if the account number is unchanged. Otherwise, provide the full account number.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\OTCApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$otc_bank_resubmit_request = new \GateApi\Model\OtcBankResubmitRequest(); // \GateApi\Model\OtcBankResubmitRequest | 

try {
    $result = $apiInstance->resubmitOtcBank($otc_bank_resubmit_request);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling OTCApi->resubmitOtcBank: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **otc_bank_resubmit_request** | [**\GateApi\Model\OtcBankResubmitRequest**](../Model/OtcBankResubmitRequest.md)|  |

### Return type

[**\GateApi\Model\OtcBankMutationResponse**](../Model/OtcBankMutationResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## createOtcUploadPreUpload

> \GateApi\Model\OtcUploadPreUploadResponse createOtcUploadPreUpload($otc_upload_pre_upload_request)

Pre-upload file (temporary bucket)

Get temporary upload credentials. Post fields unchanged to url, add file last (1 byte to 10 MB), then submit the business request after upload.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\OTCApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$otc_upload_pre_upload_request = new \GateApi\Model\OtcUploadPreUploadRequest(); // \GateApi\Model\OtcUploadPreUploadRequest | 

try {
    $result = $apiInstance->createOtcUploadPreUpload($otc_upload_pre_upload_request);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling OTCApi->createOtcUploadPreUpload: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **otc_upload_pre_upload_request** | [**\GateApi\Model\OtcUploadPreUploadRequest**](../Model/OtcUploadPreUploadRequest.md)|  |

### Return type

[**\GateApi\Model\OtcUploadPreUploadResponse**](../Model/OtcUploadPreUploadResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## markOtcOrderPaid

> \GateApi\Model\OtcActionResponse markOtcOrderPaid($otc_mark_order_paid_request)

Mark fiat order as paid (deposit confirmation)

Mark a fiat buy order as paid (deposit confirmation). **A user payment receipt must be uploaded**: `payment_receipt_file_key` is required; supported formats are jpg / jpeg / png / pdf, with a maximum size of 10 MB per file (validated jointly by the service and gateway). The compatible field name `payment_receipt` depends on the gateway and production contract. The persisted field is `otc_trade_record.payment_receipt_file_key`. The Pay Inner path is `POST .../pay/order_set_paid` (which commonly identifies orders by `client_order_id`); the Inner path corresponding to this OpenAPI operation, `POST /order/paid`, still primarily uses `order_id`. If the gateway standardizes on the merchant order ID, follow the gateway documentation.  **Recommended pre-upload flow**: first call `POST /otc/upload/pre_upload` (`scene=general`) and upload directly to the temporary bucket, then pass the returned **base64 `file_key` unchanged** (do not decode) to this endpoint. The service validates the uid and object existence before moving the object to the production bucket. A cross-user key returns `Invalid parameters file_key`; an object that has not been uploaded returns `Invalid parameters file not uploaded`. The legacy flow using a base64 key for an object uploaded directly to the production bucket remains supported.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\OTCApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$otc_mark_order_paid_request = new \GateApi\Model\OtcMarkOrderPaidRequest(); // \GateApi\Model\OtcMarkOrderPaidRequest | 

try {
    $result = $apiInstance->markOtcOrderPaid($otc_mark_order_paid_request);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling OTCApi->markOtcOrderPaid: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **otc_mark_order_paid_request** | [**\GateApi\Model\OtcMarkOrderPaidRequest**](../Model/OtcMarkOrderPaidRequest.md)|  |

### Return type

[**\GateApi\Model\OtcActionResponse**](../Model/OtcActionResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## cancelOtcOrder

> \GateApi\Model\OtcActionResponse cancelOtcOrder($order_id)

Fiat order cancellation

Cancel fiat order

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\OTCApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$order_id = 'order_id_example'; // string | Order ID

try {
    $result = $apiInstance->cancelOtcOrder($order_id);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling OTCApi->cancelOtcOrder: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **string**| Order ID |

### Return type

[**\GateApi\Model\OtcActionResponse**](../Model/OtcActionResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## listOtcOrders

> \GateApi\Model\OtcOrderListResponse listOtcOrders($type, $fiat_currency, $crypto_currency, $start_time, $end_time, $status, $pn, $ps)

Fiat order list

Query the fiat order list with filters such as type, currency, time range, and status

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\OTCApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$associate_array['type'] = 'type_example'; // string | BUY for on-ramp, SELL for off-ramp
$associate_array['fiat_currency'] = 'fiat_currency_example'; // string | Fiat currency
$associate_array['crypto_currency'] = 'crypto_currency_example'; // string | Digital currency
$associate_array['start_time'] = 'start_time_example'; // string | starttime   for example : 2025-09-09
$associate_array['end_time'] = 'end_time_example'; // string | endtime  for example :2025-09-09
$associate_array['status'] = 'status_example'; // string | DONE: completed CANCEL: canceled PROCESSING: in progress DISBURSED: disbursed
$associate_array['pn'] = 'pn_example'; // string | Page number
$associate_array['ps'] = 'ps_example'; // string | Number of items per page

try {
    $result = $apiInstance->listOtcOrders($associate_array);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling OTCApi->listOtcOrders: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

Note: the input parameter is an associative array with the keys listed as the parameter name below.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **type** | **string**| BUY for on-ramp, SELL for off-ramp | [optional]
 **fiat_currency** | **string**| Fiat currency | [optional]
 **crypto_currency** | **string**| Digital currency | [optional]
 **start_time** | **string**| starttime   for example : 2025-09-09 | [optional]
 **end_time** | **string**| endtime  for example :2025-09-09 | [optional]
 **status** | **string**| DONE: completed CANCEL: canceled PROCESSING: in progress DISBURSED: disbursed | [optional]
 **pn** | **string**| Page number | [optional]
 **ps** | **string**| Number of items per page | [optional]

### Return type

[**\GateApi\Model\OtcOrderListResponse**](../Model/OtcOrderListResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## listStableCoinOrders

> \GateApi\Model\OtcStableCoinOrderListResponse listStableCoinOrders($page_size, $page_number, $coin_name, $start_time, $end_time, $status)

Stablecoin order list

Query stablecoin order list with filtering by currency, time range, status, etc.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\OTCApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$associate_array['page_size'] = '10'; // string | Number of records per page
$associate_array['page_number'] = '1'; // string | Page number
$associate_array['coin_name'] = 'USDT'; // string | ordercurrency
$associate_array['start_time'] = 'start_time_example'; // string | Start Time
$associate_array['end_time'] = 'end_time_example'; // string | End time
$associate_array['status'] = 'status_example'; // string | Status: PROCESSING: in progress / DONE：completed / FAILED: failed

try {
    $result = $apiInstance->listStableCoinOrders($associate_array);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling OTCApi->listStableCoinOrders: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

Note: the input parameter is an associative array with the keys listed as the parameter name below.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page_size** | **string**| Number of records per page | [optional]
 **page_number** | **string**| Page number | [optional]
 **coin_name** | **string**| ordercurrency | [optional]
 **start_time** | **string**| Start Time | [optional]
 **end_time** | **string**| End time | [optional]
 **status** | **string**| Status: PROCESSING: in progress / DONE：completed / FAILED: failed | [optional]

### Return type

[**\GateApi\Model\OtcStableCoinOrderListResponse**](../Model/OtcStableCoinOrderListResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## getStableCoinOrderDetail

> \GateApi\Model\OtcStableCoinOrderDetailResponse getStableCoinOrderDetail(["merchant_order_id" => "SC-82"])

Stablecoin order details

Retrieve one online stablecoin order for the current user. Provide exactly one of `order_id` and `merchant_order_id`. For an online order with a merchant order ID, both lookup methods return the stored `merchant_order_id`. The field is omitted if no ID was assigned. For example, if the creation response was lost, use `GET /otc/stable_coin/order/detail?merchant_order_id=SC-82`. The Flash Swap ID, `client_order_id`, cannot be used for this query. The strings `pay_amount`, `get_amount`, `actual_get_amount` and `rate` are scaled by 10^8. Divide each by 10^8 for the actual value. The order list returns display values. Before funds are issued, `actual_get_amount` may be null. No conversion is needed in that case. A response with `code=0` indicates a successful query. The order status is `PROCESSING` (in progress), `DONE` (completed) or `FAILED` (failed). The `transfer_status` field retains the raw transfer status.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\OTCApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getStableCoinOrderDetail(["merchant_order_id" => "SC-82"]);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling OTCApi->getStableCoinOrderDetail: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

Note: the input parameter is an associative array with the keys listed as the parameter name below.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **int**| Platform order ID from data.order_id in the creation response or data.lists[].id in the order list. Specify this or merchant_order_id. | [optional]
 **merchant_order_id** | **string**| Merchant order ID supplied at creation. Specify this or order_id. | [optional]

### Return type

[**\GateApi\Model\OtcStableCoinOrderDetailResponse**](../Model/OtcStableCoinOrderDetailResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


## getOtcOrderDetail

> \GateApi\Model\OtcOrderDetailResponse getOtcOrderDetail(["merchant_order_id" => "FIAT-265"])

Fiat order details

Retrieve a fiat order for the current user. Provide exactly one of `order_id` and `merchant_order_id`. For an online order with a merchant order ID, both lookup methods return the stored `merchant_order_id`. The field is omitted if no ID was assigned. Only online orders support lookup by merchant order ID, for example `GET /otc/order/detail?merchant_order_id=FIAT-265`. Omit `order_type` or set it to `1` for this lookup.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Gate APIv4 authorization: apiv4
$config = GateApi\Configuration::getDefaultConfiguration()->setKey('YOUR_API_KEY')->setSecret('YOUR_API_SECRET');


$apiInstance = new GateApi\Api\OTCApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getOtcOrderDetail(["merchant_order_id" => "FIAT-265"]);
    print_r($result);
} catch (GateApi\GateApiException $e) {
    echo "Gate API Exception: label: {$e->getLabel()}, message: {$e->getMessage()}" . PHP_EOL;
} catch (Exception $e) {
    echo 'Exception when calling OTCApi->getOtcOrderDetail: ', $e->getMessage(), PHP_EOL;
}
?>
```

### Parameters

Note: the input parameter is an associative array with the keys listed as the parameter name below.


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **string**| Platform order ID. Specify this or merchant_order_id. | [optional]
 **merchant_order_id** | **string**| Merchant order ID supplied at creation. Specify this or order_id. | [optional]
 **order_type** | **int**| Order type. 1 for online, 2 for offline. When querying by merchant order ID, omit this parameter or use 1. | [optional] [default to 1]

### Return type

[**\GateApi\Model\OtcOrderDetailResponse**](../Model/OtcOrderDetailResponse.md)

### Authorization

[apiv4](../../README.md#apiv4)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../../README.md#documentation-for-models)
[[Back to README]](../../README.md)


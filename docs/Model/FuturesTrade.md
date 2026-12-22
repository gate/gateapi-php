# # FuturesTrade

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | Fill ID | [optional] 
**create_time** | **double** | Fill Time | [optional] 
**create_time_ms** | **double** | Trade time, with millisecond precision to 3 decimal places | [optional] 
**create_time_us** | **int** | Trade time as a Unix timestamp in microseconds. Returned only when the &#x60;timeUnit&#x60; request header is &#x60;microsecond&#x60;; otherwise omitted | [optional] 
**contract** | **string** | Futures contract | [optional] 
**size** | **string** | Trading size | [optional] 
**price** | **string** | Trade price (quote currency) | [optional] 
**is_internal** | **bool** | Deprecated | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

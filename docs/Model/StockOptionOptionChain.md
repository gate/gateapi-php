# # StockOptionOptionChain

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**underlying** | **string** | Option underlying symbol. | [optional] 
**expiration_date** | [**\DateTime**](\DateTime.md) | Option expiration date in YYYY-MM-DD format. | [optional] 
**expiration_date_ts** | **int** | Unix timestamp of the expiration date. | [optional] 
**index_price** | **string** | Underlying index price; empty when no valid value is available. | [optional] 
**list** | [**\GateApi\Model\StockOptionOptionChainItem[]**](StockOptionOptionChainItem.md) | List of query results. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

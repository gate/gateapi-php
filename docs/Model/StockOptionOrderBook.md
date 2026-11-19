# # StockOptionOrderBook

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**symbol** | **string** | Full option contract symbol. | [optional] 
**symbol_display** | **string** | Option contract name for display. | [optional] 
**bids** | [**\GateApi\Model\StockOptionOrderBookItem[]**](StockOptionOrderBookItem.md) | Bid prices; at most one level, or an empty array when no quote is available. | [optional] 
**asks** | [**\GateApi\Model\StockOptionOrderBookItem[]**](StockOptionOrderBookItem.md) | Ask prices; at most one level, or an empty array when no quote is available. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

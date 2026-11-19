# # StockOptionOrderHistoryListItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**order_id** | **string** | Order ID. | [optional] 
**symbol** | **string** | Full option contract symbol. | [optional] 
**symbol_display** | **string** | Option contract name for display. | [optional] 
**underlying** | **string** | Option underlying symbol. | [optional] 
**side** | [**\GateApi\Model\StockOptionOrderSide**](StockOptionOrderSide.md) |  | [optional] 
**order_type** | [**\GateApi\Model\StockOptionOrderType**](StockOptionOrderType.md) |  | [optional] 
**status** | **int** | Historical order status: - 3: Filled. - 4: Cancelled; the order may have been partially filled. - 5: Rejected. | [optional] 
**status_desc** | **string** | Human-readable order status description in the requested language. | [optional] 
**time_in_force** | [**\GateApi\Model\StockOptionTimeInForce**](StockOptionTimeInForce.md) |  | [optional] 
**quantity** | **string** | Order quantity. | [optional] 
**filled_quantity** | **string** | Filled quantity. | [optional] 
**price** | **string** | Order price. | [optional] 
**time_setup** | **int** | Order creation time. | [optional] 
**avg_fill_price** | **string** | Average fill price. | [optional] 
**fee** | **string** | Trading fee. | [optional] 
**time_done** | **int** | Order completion time. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

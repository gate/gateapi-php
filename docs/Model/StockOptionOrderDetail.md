# # StockOptionOrderDetail

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**order_id** | **string** | Order ID. | [optional] 
**symbol** | **string** | Full option contract symbol. | [optional] 
**symbol_display** | **string** | Option contract name for display. | [optional] 
**underlying** | **string** | Option underlying symbol. | [optional] 
**side** | [**\GateApi\Model\StockOptionOrderSide**](StockOptionOrderSide.md) |  | [optional] 
**order_type** | [**\GateApi\Model\StockOptionOrderType**](StockOptionOrderType.md) |  | [optional] 
**status** | **int** | Order status in order details. The details endpoint does not filter by status. - 1: New, validated and awaiting processing. - 2: Partially filled, with a remaining unfilled quantity. - 3: Filled, terminal. - 4: Cancelled, terminal; the order may have been partially filled. - 5: Rejected, terminal. Current orders include only 1 and 2; order history includes only 3, 4 and 5. | [optional] 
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

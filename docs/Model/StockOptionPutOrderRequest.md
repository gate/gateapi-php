# # StockOptionPutOrderRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**symbol** | **string** | Full option contract symbol to trade, obtained from the contract list or option chain. | 
**side** | [**\GateApi\Model\StockOptionOrderSide**](StockOptionOrderSide.md) |  | 
**order_type** | [**\GateApi\Model\StockOptionOrderType**](StockOptionOrderType.md) |  | 
**time_in_force** | [**\GateApi\Model\StockOptionTimeInForce**](StockOptionTimeInForce.md) |  | 
**price** | **string** | Limit order price as a positive plain decimal string, up to 64 characters, without scientific notation. Required for limit orders and ignored for market orders. | [optional] 
**quantity** | **string** | Order quantity as a positive decimal string within the contract&#39;s minimum and maximum order quantities. | 
**client_order_id** | **string** | Optional custom order identifier, up to 30 UTF-8 bytes. Generated automatically when omitted or whitespace-only. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

# # CrossexPredictionOrder

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**user_id** | **int** | User ID | [optional] 
**order_id** | **int** | Order ID | [optional] 
**text** | **string** | User-defined Order ID | [optional] 
**symbol** | **string** | Market symbol | [optional] 
**outcome** | **string** | Outcome (YES or NO) | [optional] 
**side** | **string** | Order side (BUY or SELL) | [optional] 
**type** | **string** | Order type (LIMIT or MARKET) | [optional] 
**attribute** | **string** | Order attribute (COMMON for a regular order or PREDICTION_SETTLEMENT for a settlement order) | [optional] 
**qty** | **string** | Number of shares ordered | [optional] 
**quote_qty** | **string** | Market buy amount | [optional] 
**price** | **string** | Order price | [optional] 
**executed_qty** | **string** | Total shares filled | [optional] 
**executed_avg_price** | **string** | Average fill price | [optional] 
**executed_amount** | **string** | Total value of fills | [optional] 
**time_in_force** | **string** | Time in force | [optional] 
**state** | **string** | Order status (NEW, OPEN, PARTIALLY_FILLED, FILLED, CANCELLED, REJECT, or FAIL) | [optional] 
**reason** | **string** | Reason for the order status | [optional] 
**last_executed_qty** | **string** | Shares in the most recent fill | [optional] 
**last_executed_price** | **string** | Price of the most recent fill | [optional] 
**last_executed_amount** | **string** | Value of the most recent fill | [optional] 
**fee** | **string** | Fee | [optional] 
**fee_coin** | **string** | Fee currency | [optional] 
**create_time** | **int** | Creation time in milliseconds | [optional] 
**update_time** | **int** | Last update time in milliseconds | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

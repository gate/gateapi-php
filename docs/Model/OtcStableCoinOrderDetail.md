# # OtcStableCoinOrderDetail

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | Order ID | 
**uid** | **int** | User ID | [optional] 
**trade_no** | **string** | Transaction reference number | 
**source** | **string** | Order Origin | [optional] 
**pay_coin** | **string** | Payment currency | 
**get_coin** | **string** | Received currency | 
**pay_amount** | **string** | Payment amount as a string scaled by 10^8 | 
**get_amount** | **string** | Receive amount as a string scaled by 10^8 | 
**actual_get_amount** | **string** | Actual amount delivered as a string scaled by 10^8. May be null before delivery. | [optional] 
**rate** | **string** | Exchange rate as a string scaled by 10^8. The rate is pay_amount / get_amount. | 
**status** | **string** | Order display status: PROCESSING (in progress), DONE (completed), or FAILED (failed) | 
**transfer_status** | **string** | Raw transfer status, such as DONE or TRANSFER_REFUND | [optional] 
**client_order_id** | **string** | Conversion order ID | [optional] 
**paid_time** | **string** | User payment time in YYYY-MM-DD HH:mm:ss format. May be null before payment. | [optional] 
**create_time** | **string** | Creation time in YYYY-MM-DD HH:mm:ss format | 
**update_time** | **string** | Last update time in YYYY-MM-DD HH:mm:ss format. May be null. | [optional] 
**order_type** | **string** | Order type. Always the string 1 for online orders. | 
**order_type_text** | **string** | Order type label. Always Online for online orders. | 
**merchant_order_id** | **string** | Merchant order ID assigned to the online order. Both lookup methods return it when assigned. Otherwise the field is omitted. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

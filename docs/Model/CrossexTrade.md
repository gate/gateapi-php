# # CrossexTrade

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**user_id** | **string** | User ID | [optional] 
**transaction_id** | **string** | filledrecordsID | [optional] 
**order_id** | **string** | Order ID | [optional] 
**text** | **string** | User Order ID | [optional] 
**symbol** | **string** | Currency pair | [optional] 
**exchange_type** | **string** | Trading venue. For a stock or ETF fill, returns the listing market (&#x60;US&#x60;, &#x60;HK&#x60;, &#x60;KR&#x60;, or &#x60;JP&#x60;). | [optional] 
**business_type** | **string** | Business type. The value is &#x60;STOCK&#x60; for a stock or &#x60;ETF&#x60; for an ETF. | [optional] 
**side** | **string** | Buy/Sell Direction | [optional] 
**qty** | **string** | Trading size | [optional] 
**price** | **string** | Fill price. Stocks and ETFs use the listing market currency (USD/HKD/KRW/JPY) | [optional] 
**fx_rate** | **string** | Settlement exchange rate used for this stock or ETF fill, as a decimal string. The value is the amount of USDT per unit of the listing market&#39;s quote currency. This field may be absent from older fills. | [optional] 
**fee** | **string** | Fee | [optional] 
**fee_coin** | **string** | Fee currency | [optional] 
**fee_rate** | **string** | Fee Rate | [optional] 
**match_role** | **string** | Filled Role | [optional] 
**rpnl** | **string** | Realized P&amp;L | [optional] 
**position_mode** | **string** | Position Mode | [optional] 
**position_side** | **string** | Position Direction | [optional] 
**create_time** | **string** | Created time | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

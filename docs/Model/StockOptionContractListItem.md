# # StockOptionContractListItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**symbol** | **string** | Full option contract symbol. | [optional] 
**symbol_display** | **string** | Option contract name for display. | [optional] 
**underlying** | **string** | Option underlying symbol. | [optional] 
**exchange** | **string** | Trading market. | [optional] 
**expiration_date** | [**\DateTime**](\DateTime.md) | Option expiration date in YYYY-MM-DD format. | [optional] 
**settlement_date** | [**\DateTime**](\DateTime.md) | Option settlement date in YYYY-MM-DD format. | [optional] 
**strike_price** | **string** | Strike price. | [optional] 
**option_type** | [**\GateApi\Model\StockOptionOptionType**](StockOptionOptionType.md) |  | [optional] 
**multiplier** | **string** | Contract multiplier. | [optional] 
**open_interest** | **string** | Open interest. | [optional] 
**quote_currency** | **string** | Quote currency. | [optional] 
**settlement_type** | **string** | Settlement type. | [optional] 
**trade_status** | [**\GateApi\Model\StockOptionTradeStatus**](StockOptionTradeStatus.md) |  | [optional] 
**trade_mode** | [**\GateApi\Model\StockOptionTradeMode**](StockOptionTradeMode.md) |  | [optional] 
**price_precision** | **int** | Number of decimal places for prices. | [optional] 
**min_order_volume** | **string** | Minimum order quantity. | [optional] 
**max_order_volume** | **string** | Maximum order quantity. | [optional] 
**step_order_volume** | **string** | Order quantity increment. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

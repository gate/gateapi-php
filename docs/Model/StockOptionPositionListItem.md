# # StockOptionPositionListItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**symbol** | **string** | Full option contract symbol. | [optional] 
**symbol_display** | **string** | Option contract name for display. | [optional] 
**underlying** | **string** | Option underlying symbol. | [optional] 
**side** | **string** | Position side. - long: Long position. - short: Short position. | [optional] 
**open_time** | **int** | Position opening time as a Unix timestamp in seconds; 0 when unavailable. | [optional] 
**quantity** | **string** | Position quantity. | [optional] 
**available** | **string** | Available quantity; currently equal to quantity. | [optional] 
**frozen** | **string** | Frozen quantity; may be empty when not calculated separately. | [optional] 
**avg_entry_price** | **string** | Average entry price. | [optional] 
**last_price** | **string** | Last traded price; 0 when no valid value is available. | [optional] 
**mark_price** | **string** | Mark price; 0 when no valid value is available. | [optional] 
**previous_close** | **string** | Previous closing price. If no valid positive value exists, this field may be empty and daily PnL calculation is skipped. | [optional] 
**market_value** | **string** | Market value &#x3D; valuation price × signed position quantity × contract multiplier. The valuation price is selected by &#x60;price_type&#x60; (&#x60;latest&#x60; uses last_price; &#x60;mark&#x60; uses mark_price). | [optional] 
**unrealized_pnl** | **string** | Unrealized PnL &#x3D; (valuation price - average entry price) × signed position quantity × contract multiplier. Returns 0 if the average entry price or quantity is invalid. The valuation price follows the same rules as market_value. | [optional] 
**today_pnl** | **string** | Daily PnL for this contract. Requires a valid previous_close; 0 if unavailable. The valuation price follows the same rules as market_value. | [optional] 
**today_buy_qty** | **string** | Quantity bought today (user&#39;s daily trading totals). | [optional] 
**today_sell_qty** | **string** | Quantity sold today (user&#39;s daily trading totals). | [optional] 
**today_buy_value** | **string** | Amount bought today (user&#39;s daily trading totals). | [optional] 
**today_sell_value** | **string** | Amount sold today (user&#39;s daily trading totals). | [optional] 
**trade_status** | [**\GateApi\Model\StockOptionTradeStatus**](StockOptionTradeStatus.md) |  | [optional] 
**trade_mode** | [**\GateApi\Model\StockOptionTradeMode**](StockOptionTradeMode.md) |  | [optional] 
**multiplier** | **string** | Contract multiplier. | [optional] 
**price_precision** | **int** | Number of decimal places for prices. | [optional] 
**min_order_volume** | **string** | Minimum order quantity. | [optional] 
**max_order_volume** | **string** | Maximum order quantity. | [optional] 
**step_order_volume** | **string** | Order quantity increment. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

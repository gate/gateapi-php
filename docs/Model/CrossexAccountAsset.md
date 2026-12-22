# # CrossexAccountAsset

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**user_id** | **string** | User ID | [optional] 
**coin** | **string** | Currency | [optional] 
**exchange_type** | **string** | Exchange | [optional] 
**price** | **string** | Asset valuation price in USDT. Returns &#x60;\&quot;1\&quot;&#x60; for USDT. For other assets, returns the index price if available, or the latest price for the corresponding spot pair if no index price is available. | [optional] 
**balance** | **string** | Balance | [optional] 
**upnl** | **string** | Unrealized P&amp;L | [optional] 
**equity** | **string** | Net margin equity for the currency | [optional] 
**futures_initial_margin** | **string** | Currency-specific futures initial margin. This value is populated for futures settlement currencies (USDT/USDC/USD) | [optional] 
**futures_maintenance_margin** | **string** | Currency-specific futures maintenance margin. This value is populated for futures settlement currencies (USDT/USDC/USD) | [optional] 
**borrowing_initial_margin** | **string** | Currency-specific margin trading initial margin. This value is populated for margin or futures settlement currencies (USDT/USDC/USD) | 
**borrowing_maintenance_margin** | **string** | Currency-specific margin trading maintenance margin. This value is populated for margin or futures settlement currencies (USDT/USDC/USD) | 
**available_balance** | **string** | Available Balance | [optional] 
**liability** | **string** | Liability for the currency. This value is populated only for USDT, USDC, or USD | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

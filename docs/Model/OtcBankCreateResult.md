# # OtcBankCreateResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bank_id** | **int** | New bank ID as a JSON integer, consistent across legacy and compliance flows. | [optional] 
**status** | **int** | 1&#x3D;approved; 2&#x3D;pending; 3&#x3D;editing; 90&#x3D;invalid; 99&#x3D;rejected or an old replaced record; 100&#x3D;deleted. | [optional] 
**submission_version** | **int** | Server-side submission round. | [optional] 
**quota** | [**\GateApi\Model\OtcBankQuota**](OtcBankQuota.md) |  | [optional] 
**error_key** | **string** | Business error identifier. | [optional] 
**errors** | **map[string,string]** | Mapping from field paths to errors, such as bank_materials.bank_statement.0.key. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

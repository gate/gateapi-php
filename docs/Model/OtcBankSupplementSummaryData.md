# # OtcBankSupplementSummaryData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**has_pending** | **bool** | Whether supplementation currently requires user action. | [optional] 
**count** | **int** | Number requiring user action. | [optional] 
**pending_count** | **int** | Compatibility pending count from the same source as count. | [optional] 
**deadline_at** | [**\DateTime**](\DateTime.md) | Deadline of an active supplementation campaign; null if not configured. UTC. | [optional] 
**update_url** | **string** | Bank management or supplementation entry; may be empty if not configured. | [optional] 
**error_key** | **string** | Business error identifier. | [optional] 
**message_key** | **string** | Translation key. | [optional] 
**message_params** | [**\GateApi\Model\OtcBankMessageParams**](OtcBankMessageParams.md) |  | [optional] 
**limit** | **int** | Effective limit. | [optional] 
**quota** | [**\GateApi\Model\OtcBankQuota**](OtcBankQuota.md) |  | [optional] 
**add_bank_permission** | [**\GateApi\Model\OtcBankAddPermission**](OtcBankAddPermission.md) |  | [optional] 
**errors** | **map[string,string]** | Mapping from field paths to errors, such as bank_materials.bank_statement.0.key. | [optional] 
**pending_dependencies** | **string[]** | Dependencies that are not ready. | [optional] 
**current_bank_id** | **string** | Bank ID as a decimal string. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

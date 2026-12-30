# # OtcBankMutationData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bank_id** | **string** | Bank ID as a decimal string. | [optional] 
**original_bank_id** | **string** | Bank ID as a decimal string. | [optional] 
**current_bank_id** | **string** | Bank ID as a decimal string. | [optional] 
**previous_bank_id** | **string** | Previous record replaced by an ordinary rejected-bank resubmission. | [optional] 
**status** | **int** | 1&#x3D;approved; 2&#x3D;pending; 3&#x3D;editing; 90&#x3D;invalid; 99&#x3D;rejected or an old replaced record; 100&#x3D;deleted. | [optional] 
**submission_version** | **int** | Server-side submission round. | [optional] 
**supplement_status** | **string** | none&#x3D;not required; to_submit&#x3D;awaiting submission; reviewing&#x3D;under review; reject&#x3D;rejected; pass&#x3D;approved. | [optional] 
**quota** | [**\GateApi\Model\OtcBankQuota**](OtcBankQuota.md) |  | [optional] 
**activation_pending** | **bool** | Whether both reviews passed but quota activation is pending. | [optional] 
**activation_block_reason** | **string** | BANK_LIMIT_ACTIVE_REACHED&#x3D;concurrent capacity is exhausted; null when not blocked. | [optional] 
**default_bank_id** | **string** | Default bank ID after the operation; null if absent. | [optional] 
**has_default_bank** | **bool** | Whether a default bank exists after the operation. | [optional] 
**delete_target** | **string** | current_bank&#x3D;current bank; application&#x3D;supplement application; replaced_alias&#x3D;replaced old bank. | [optional] 
**error_key** | **string** | Business error identifier. | [optional] 
**message_key** | **string** | Translation key. | [optional] 
**message_params** | [**\GateApi\Model\OtcBankMessageParams**](OtcBankMessageParams.md) |  | [optional] 
**limit** | **int** | Effective limit. | [optional] 
**add_bank_permission** | [**\GateApi\Model\OtcBankAddPermission**](OtcBankAddPermission.md) |  | [optional] 
**errors** | **map[string,string]** | Mapping from field paths to errors, such as bank_materials.bank_statement.0.key. | [optional] 
**pending_dependencies** | **string[]** | Dependencies that are not ready. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

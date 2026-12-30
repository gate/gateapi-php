# # OtcBankSupplementRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**original_bank_id** | **string** | Current original bank ID, not the rejected application ID. | 
**request_id** | **string** | Action idempotency key. The same key and payload replay the original result; a changed payload conflicts. | 
**material_schema_version** | **int** | 2&#x3D;categorized material schema. | [optional] 
**bank_materials** | [**\GateApi\Model\OtcBankMaterials**](OtcBankMaterials.md) |  | [optional] 
**binding_reason** | **string** | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason. | [optional] 
**withdrawal_relationship** | **string** | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship. | [optional] 
**agreement_version** | **string** | Send agreement.version only when requires_confirmation&#x3D;true. | [optional] 
**agreement_accepted** | **bool** | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

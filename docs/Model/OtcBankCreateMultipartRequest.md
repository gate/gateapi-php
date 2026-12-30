# # OtcBankCreateMultipartRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bank_account_name** | **string** | Bank account holder name in plain UTF-8. | 
**bank_name** | **string** |  | 
**bank_country** | **string** |  | 
**bank_address** | **string** |  | 
**iban** | **string** |  | 
**swift** | **string** |  | 
**remittance_line_number** | **string** |  | [optional] 
**agent_bank_name** | **string** |  | [optional] 
**agent_bank_swift** | **string** |  | [optional] 
**documentation_file** | **string** | Multipart direct upload; mutually exclusive with documentation_file_key | [optional] 
**documentation_file_key** | **string** | Pre-upload mode; file_key returned by pre_upload (plaintext or base64 accepted) | [optional] 
**file_type** | **string** | Required when using documentation_file_key; plaintext MIME or its base64 | [optional] 
**request_id** | **string** | Action idempotency key. The same key and payload replay the original result; a changed payload conflicts. | [optional] 
**material_schema_version** | **int** | 2&#x3D;categorized material schema. | [optional] 
**bank_materials** | **string** | JSON object text containing categorized key/file_type references. An empty object does not clear all categories. | [optional] 
**binding_reason** | **string** | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason. | [optional] 
**withdrawal_relationship** | **string** | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship. | [optional] 
**agreement_version** | **string** | Send agreement.version only when requires_confirmation&#x3D;true. | [optional] 
**agreement_accepted** | **bool** | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

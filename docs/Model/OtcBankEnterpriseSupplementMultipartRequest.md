# # OtcBankEnterpriseSupplementMultipartRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uid** | **string** |  | [optional] 
**bank_id** | **string** |  | 
**certificate** | **string** | Business license / registration certificate file content (multipart file field, binary/Base64) | [optional] 
**share_holders** | **string** | Register of shareholders file content (multipart file field, binary/Base64) | [optional] 
**passport** | **string** | Legal representative / shareholder passport file content (multipart file field, binary/Base64) | [optional] 
**share_holding_structure** | **string** | Ownership structure chart file content (multipart file field, binary/Base64) | [optional] 
**funds_statement** | **string** | Proof-of-funds file content (multipart file field, binary/Base64, optional) | [optional] 
**additional** | **string** | Other supplementary material file content (multipart file field, binary/Base64, optional) | [optional] 
**relationship_proof** | **string** | Optional. JSON string of relationship_proof. | [optional] 
**supplement_type** | **string** | material_supplement: ordinary material supplement; compliance_supplement: compliance supplement for an existing bank. Omission defaults to ordinary supplementation, but server-side supplement source 1 or 2 selects the compliance flow automatically. | [optional] 
**request_id** | **string** | Supply an explicit idempotency key of 1–64 characters. If omitted, the server generates an identifier for this action only; retries across requests are not guaranteed to replay. | [optional] 
**material_schema_version** | **int** | 2&#x3D;categorized material schema. | [optional] 
**binding_reason** | **string** | Binding reason; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.binding_reason. | [optional] 
**withdrawal_relationship** | **string** | Withdrawal relationship; always required for corporate non-same-name banks, otherwise subject to material rules. UTF-8 string, at most 500 characters. When required, omitted, empty or whitespace-only input returns 71100100/data.errors.withdrawal_relationship. | [optional] 
**agreement_version** | **string** | Send agreement.version only when requires_confirmation&#x3D;true. | [optional] 
**agreement_accepted** | **bool** | Send true only when confirmation is required and the user explicitly agrees. Otherwise omit this field. | [optional] 
**bank_materials** | **string** | JSON object string for categorized compliance evidence; categories, file references and empty arrays follow OtcBankMaterials. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

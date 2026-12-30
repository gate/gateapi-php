# # OtcBankSupplementChecklistResponseData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**user_type** | **string** | personal&#x3D;individual; enterprise&#x3D;enterprise. | 
**items** | [**\GateApi\Model\OtcBankSupplementChecklistItem[]**](OtcBankSupplementChecklistItem.md) |  | 
**quota** | [**\GateApi\Model\OtcBankQuota**](OtcBankQuota.md) |  | [optional] 
**is_same_name_account** | **int** | 0&#x3D;non-same-name; 1&#x3D;same-name; null&#x3D;no holder-name context. | [optional] 
**material_rule_version** | **string** | Current material-rule version. A fallback version does not establish submission readiness. | [optional] 
**skip_material_page** | **bool** | Whether document entry can be skipped. For a company account in another name, both explanations are required even when documents are reused, so this is false. | [optional] 
**material_reuse** | [**\GateApi\Model\OtcBankMaterialReuse**](OtcBankMaterialReuse.md) |  | [optional] 
**agreement** | [**\GateApi\Model\OtcBankAgreement**](OtcBankAgreement.md) |  | [optional] 
**readiness** | [**\GateApi\Model\OtcBankReadiness**](OtcBankReadiness.md) |  | [optional] 
**pending_dependencies** | **string[]** | Pending dependencies. items&#x3D;[] does not mean that no materials are required. | [optional] 
**kyc_pending_items** | **string[]** | Markers for new KYC dependencies; they do not change the API exemptions for address proof and liveness. | [optional] 
**bank** | [**\GateApi\Model\OtcBankComplianceDetail**](OtcBankComplianceDetail.md) |  | [optional] 
**error_key** | **string** | Business error identifier. | [optional] 
**message_key** | **string** | Translation key. | [optional] 
**message_params** | [**\GateApi\Model\OtcBankMessageParams**](OtcBankMessageParams.md) |  | [optional] 
**limit** | **int** | Effective limit. | [optional] 
**add_bank_permission** | [**\GateApi\Model\OtcBankAddPermission**](OtcBankAddPermission.md) |  | [optional] 
**errors** | **map[string,string]** | Mapping from field paths to errors, such as bank_materials.bank_statement.0.key. | [optional] 
**current_bank_id** | **string** | Bank ID as a decimal string. | [optional] 
**supplement_type** | **string** | material_supplement: ordinary material supplement; compliance_supplement: compliance supplement for an existing bank. Omission defaults to ordinary supplementation, but server-side supplement source 1 or 2 selects the compliance flow automatically. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

# # OtcUploadPreUploadData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**file_key** | **string** | Base64 file path. Pass it unchanged for payment receipts. Decode once for the key in bank_materials and relationship_proof. | 
**url** | **string** | S3 direct upload URL | 
**fields** | [**\GateApi\Model\OtcUploadPreUploadPolicyFields**](OtcUploadPreUploadPolicyFields.md) |  | 
**expires_in** | **int** | Policy validity period in seconds; currently 5400 (90 minutes); aligns with &#x60;expiration&#x60; in &#x60;fields.Policy&#x60;; call this endpoint again after expiry | 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

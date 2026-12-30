# # OtcBankListItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Bank card ID (used when placing an order; the synonymous &#x60;bank_id&#x60; field has been consolidated into &#x60;id&#x60;) | 
**bank_account_name** | **string** | Bank account name | 
**bank_name** | **string** | Bank name | 
**bank_country** | **string** | Bank country | [optional] 
**bank_address** | **string** | Bank address | [optional] 
**iban** | **string** | Masked account number or IBAN. Omit it on resubmission if unchanged; submit the full account number when changed. | [optional] 
**swift** | **string** | SWIFT code | [optional] 
**remittance_line_number** | **string** | Remittance routing number | [optional] 
**agent_bank_name** | **string** | Correspondent bank name | [optional] 
**agent_bank_swift** | **string** | Correspondent bank SWIFT code | [optional] 
**submit_time** | **string** | Submission time | [optional] 
**update_time** | **string** | Update time | [optional] 
**status** | **string** | String status: 1&#x3D;approved; 2&#x3D;pending; 3&#x3D;editing; 90&#x3D;invalid; 99&#x3D;rejected or an old replaced record; 100&#x3D;deleted. | [optional] 
**is_default** | **int** | Whether it is the default bank card. 1 - Yes, 0 - No | [optional] 
**bank_id** | **string** | Bank ID as a decimal string. | [optional] 
**current_bank_id** | **string** | Current effective bank ID after a successful replacement. | [optional] 
**bank_country_name** | **string** | Bank country or region name. | [optional] 
**iban_masked** | **string** | Masked account number, displayed consistently with iban. | [optional] 
**is_same_name_account** | **int** | 0&#x3D;non-same-name; 1&#x3D;same-name, determined by the server. | [optional] 
**is_corporate** | **int** | 0&#x3D;individual bank; 1&#x3D;corporate bank. | [optional] 
**compliance_status** | **string** | Compliance review: pending&#x3D;awaiting review; pass&#x3D;approved; reject&#x3D;rejected. | [optional] 
**channel_status** | **string** | Channel review: pending&#x3D;awaiting review; pass&#x3D;approved; reject&#x3D;rejected. | [optional] 
**channel_pending_reason** | **string** | to_authenticate&#x3D;awaiting authentication; reviewing&#x3D;channel review in progress; null&#x3D;no applicable detail. | [optional] 
**supplement_status** | **string** | none&#x3D;not required; to_submit&#x3D;awaiting submission; reviewing&#x3D;under review; reject&#x3D;rejected; pass&#x3D;approved. | [optional] 
**review_version** | **int** | Latest version of the rejected application for resubmission; do not increment it locally. | [optional] 
**submission_version** | **int** | Server-side submission round. | [optional] 
**allowed_actions** | **string[]** | Server-authorized actions: delete&#x3D;delete; view&#x3D;details; supplement&#x3D;supplement; resubmit&#x3D;resubmit rejection; set_default&#x3D;set default; bind_new&#x3D;add a new bank. | [optional] 
**binding_reason** | **string** | Reason for binding a non-same-name bank, at most 500 characters; empty if unavailable. | [optional] 
**withdrawal_relationship** | **string** | Withdrawal relationship explanation, at most 500 characters; empty if unavailable. | [optional] 
**original_bank_id** | **string** | Bank ID as a decimal string. | [optional] 
**active_supplement_bank_id** | **string** | Bank ID as a decimal string. | [optional] 
**replaced_by_bank_id** | **string** | Bank ID as a decimal string. | [optional] 
**compliance_memo** | **string** | Compliance review notes. | [optional] 
**channel_memo** | **string** | Channel review notes. | [optional] 
**reject_reason** | **string** | Current rejection reason. | [optional] 
**supplement_reject_reason** | **string** | Supplement rejection reason. | [optional] 
**approved_at** | [**\DateTime**](\DateTime.md) | Approval time for the current application. UTC. | [optional] 
**first_approved_at** | [**\DateTime**](\DateTime.md) | First approval time. UTC. | [optional] 
**cooling_off_expire_at** | [**\DateTime**](\DateTime.md) | Cooling-off deadline; normally 24 hours for same-name and 48 hours for non-same-name new banks, subject to server policy. UTC. | [optional] 
**deadline_at** | [**\DateTime**](\DateTime.md) | Deadline of an active supplementation campaign; null if not configured. UTC. | [optional] 
**cooling_off_remaining_seconds** | **int** | Remaining cooling-off seconds. | [optional] 
**can_order** | **bool** | Whether bank lifecycle conditions allow orders; other trading admission checks still apply. | [optional] 
**can_delete** | **bool** | Whether deletion is currently allowed. | [optional] 
**activation_pending** | **bool** | Whether both reviews passed but quota activation is pending. | [optional] 
**supplement_overdue** | **bool** | Whether supplementation is overdue. | [optional] 
**activation_block_reason** | **string** | BANK_LIMIT_ACTIVE_REACHED&#x3D;concurrent capacity is exhausted; null when not blocked. | [optional] 
**trade_block_reason** | **string** | BANK_COOLING_OFF&#x3D;cooling-off period; BANK_SUPPLEMENT_EXPIRED&#x3D;overdue supplementation; null when not blocked. | [optional] 
**supplement_source** | **string** | none&#x3D;none; legacy_rollout&#x3D;historical migration; missing_statement&#x3D;missing bank statement. | [optional] 
**lifecycle_reject_reason** | **string** | supplement_expired&#x3D;rejected for overdue supplementation; otherwise null. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

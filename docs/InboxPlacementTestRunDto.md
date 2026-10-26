# MailSlurp::Object::InboxPlacementTestRunDto

## Load the model package
```perl
use MailSlurp::Object::InboxPlacementTestRunDto;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  | 
**remote_test_id** | **string** |  | 
**mode** | **string** |  | [optional] 
**status** | **string** |  | [optional] 
**report_status** | **string** |  | [optional] 
**requested_segment** | **string** |  | [optional] 
**seedlist_profile** | **string** |  | [optional] 
**sender_domain** | **string** |  | [optional] 
**from_email** | **string** |  | [optional] 
**subject_hint** | **string** |  | [optional] 
**tracking_token** | **string** |  | [optional] 
**seed_addresses** | **ARRAY[string]** |  | 
**seed_address_formats** | **HASH[string,string]** |  | 
**total_targets** | **int** |  | 
**matched_targets** | **int** |  | 
**inbox_targets** | **int** |  | 
**spam_targets** | **int** |  | 
**not_received_targets** | **int** |  | 
**started_at** | **DateTime** |  | [optional] 
**first_match_at** | **DateTime** |  | [optional] 
**completed_at** | **DateTime** |  | [optional] 
**expires_at** | **DateTime** |  | [optional] 
**last_event_at** | **DateTime** |  | [optional] 
**last_synced_at** | **DateTime** |  | [optional] 
**billed_at** | **DateTime** |  | [optional] 
**created_at** | **DateTime** |  | 
**updated_at** | **DateTime** |  | 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



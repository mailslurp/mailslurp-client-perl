# MailSlurp::Object::DevicePreviewNativeTargetAvailabilityDto

## Load the model package
```perl
use MailSlurp::Object::DevicePreviewNativeTargetAvailabilityDto;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target** | **string** |  | 
**base_target** | **string** |  | 
**provider** | **string** |  | [optional] 
**client** | **string** |  | 
**surface** | **string** |  | 
**platform** | **string** |  | 
**form_factor** | **string** |  | 
**engine** | **string** |  | 
**appearance** | **string** |  | 
**visible** | **boolean** |  | 
**credit_cost** | **int** |  | 
**tier** | **string** |  | 
**enabled** | **boolean** |  | 
**request_queue_configured** | **boolean** |  | 
**status** | **string** |  | 
**status_reason** | **string** |  | [optional] 
**healthy_workers** | **int** |  | 
**recent_workers** | **int** |  | 
**timeout_seconds** | **int** |  | 
**available_slots** | **int** |  | 
**public_polling_workers** | **int** |  | 
**minimum_worker_release_version** | **string** |  | [optional] 
**desired_worker_release_version** | **string** |  | [optional] 
**desired_release_workers** | **int** |  | [optional] 
**desired_release_public_polling_workers** | **int** |  | [optional] 
**release_versions** | **HASH[string,int]** |  | 
**desired_lanes** | **int** |  | 
**matched_live_lanes** | **int** |  | 
**identity_mismatch_lanes** | **int** |  | 
**serving_lanes** | **int** |  | 
**spare_lanes** | **int** |  | 
**busy_lanes** | **int** |  | 
**degraded_lanes** | **int** |  | 
**quarantined_lanes** | **int** |  | 
**zero_capacity_lanes** | **int** |  | 
**incident** | [**DevicePreviewTargetIncidentDto**](DevicePreviewTargetIncidentDto) |  | [optional] 
**supported_captures** | **ARRAY[string]** | Captures this target supports, for example message_open and inbox_list. | [optional] 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



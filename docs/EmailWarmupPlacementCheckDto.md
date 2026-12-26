# MailSlurp::Object::EmailWarmupPlacementCheckDto

## Load the model package
```perl
use MailSlurp::Object::EmailWarmupPlacementCheckDto;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  | 
**program_id** | **string** |  | 
**checkpoint_day** | **int** |  | 
**type** | **string** |  | 
**status** | **string** |  | 
**scheduled_for** | **DateTime** |  | 
**inbox_placement_run_id** | **string** |  | [optional] 
**target_count** | **int** |  | 
**accepted_count** | **int** |  | 
**inbox_count** | **int** |  | 
**spam_count** | **int** |  | 
**not_received_count** | **int** |  | 
**inbox_percent** | **int** |  | 
**provider_results** | [**ARRAY[EmailWarmupProviderPlacementDto]**](EmailWarmupProviderPlacementDto) |  | 
**failure_code** | **string** |  | [optional] 
**completed_at** | **DateTime** |  | [optional] 
**created_at** | **DateTime** |  | 
**updated_at** | **DateTime** |  | 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



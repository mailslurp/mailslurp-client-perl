# MailSlurp::Object::EmailWarmupProgramAnalyticsDto

## Load the model package
```perl
use MailSlurp::Object::EmailWarmupProgramAnalyticsDto;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**program_id** | **string** |  | 
**from_date** | **DateTime** |  | 
**through_date** | **DateTime** |  | 
**progress** | [**EmailWarmupProgramProgressDto**](EmailWarmupProgramProgressDto) |  | 
**total_scheduled_sends** | **int** |  | 
**total_accepted_sends** | **int** |  | 
**total_observed_sends** | **int** |  | 
**total_failed_sends** | **int** |  | 
**attention_required_sends** | **int** |  | 
**daily_activity** | [**ARRAY[EmailWarmupDailyActivityDto]**](EmailWarmupDailyActivityDto) |  | 
**placement_checks** | [**ARRAY[EmailWarmupPlacementCheckDto]**](EmailWarmupPlacementCheckDto) |  | 
**readiness** | [**EmailWarmupReadinessDto**](EmailWarmupReadinessDto) |  | [optional] 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



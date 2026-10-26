# MailSlurp::Object::EmailWarmupOverviewDto

## Load the model package
```perl
use MailSlurp::Object::EmailWarmupOverviewDto;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**from_date** | **DateTime** |  | 
**through_date** | **DateTime** |  | 
**total_programs** | **int** |  | 
**active_programs** | **int** |  | 
**ramping_programs** | **int** |  | 
**maintenance_programs** | **int** |  | 
**paused_programs** | **int** |  | 
**attention_required_programs** | **int** |  | 
**accepted_sends** | **int** |  | 
**failed_sends** | **int** |  | 
**daily_activity** | [**ARRAY[EmailWarmupDailyActivityDto]**](EmailWarmupDailyActivityDto) |  | 
**program_progress** | [**ARRAY[EmailWarmupProgramProgressDto]**](EmailWarmupProgramProgressDto) |  | 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



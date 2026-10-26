# MailSlurp::Object::EmailWarmupReadinessDto

## Load the model package
```perl
use MailSlurp::Object::EmailWarmupReadinessDto;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **string** |  | 
**summary** | **string** |  | 
**ready_for_daily_volume** | **int** |  | 
**goal_daily_volume** | **int** |  | 
**estimated_ready_at** | **DateTime** |  | [optional] 
**today** | [**EmailWarmupTodayDto**](EmailWarmupTodayDto) |  | 
**pacing** | [**EmailWarmupPacingDto**](EmailWarmupPacingDto) |  | 
**placement_deltas** | [**ARRAY[EmailWarmupPlacementDeltaDto]**](EmailWarmupPlacementDeltaDto) |  | 
**domain_health** | [**EmailWarmupDomainHealthDto**](EmailWarmupDomainHealthDto) |  | 
**postmaster_signals** | [**EmailWarmupPostmasterSignalsDto**](EmailWarmupPostmasterSignalsDto) |  | [optional] 
**recommendations** | **ARRAY[string]** |  | 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



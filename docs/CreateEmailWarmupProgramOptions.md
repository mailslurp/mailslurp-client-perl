# MailSlurp::Object::CreateEmailWarmupProgramOptions

## Load the model package
```perl
use MailSlurp::Object::CreateEmailWarmupProgramOptions;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** |  | 
**connection_id** | **string** |  | 
**customer_intent** | **string** |  | 
**current_daily_volume** | **int** |  | 
**goal_daily_volume** | **int** |  | 
**schedule_preset** | **string** |  | 
**ramp_duration_days** | **int** |  | 
**maintenance_enabled** | **boolean** |  | 
**maintenance_daily_volume** | **int** |  | 
**send_window_start** | **string** |  | 
**send_window_end** | **string** |  | 
**time_zone** | **string** |  | 
**requested_coverage** | **string** |  | 
**baseline_test_id** | **string** |  | [optional] 
**content** | [**EmailWarmupContentOptions**](EmailWarmupContentOptions) |  | 
**sender_ownership_attested** | **boolean** |  | 
**permission_based_sending_attested** | **boolean** |  | 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



# MailSlurp::Object::EmailWarmupProgramDto

## Load the model package
```perl
use MailSlurp::Object::EmailWarmupProgramDto;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  | 
**connection_id** | **string** |  | 
**sender_email** | **string** |  | 
**name** | **string** |  | 
**customer_intent** | **string** |  | 
**execution_policy** | **string** |  | 
**program_mode** | **string** |  | 
**status** | **string** |  | 
**blockers** | **ARRAY[string]** |  | 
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
**resolved_coverage** | **string** |  | 
**baseline_test_id** | **string** |  | [optional] 
**baseline_source** | **string** |  | 
**content_source** | **string** |  | 
**content** | [**EmailWarmupContentOptions**](EmailWarmupContentOptions) |  | 
**content_hash** | **string** |  | 
**sender_ownership_attested_at** | **DateTime** |  | 
**permission_based_sending_attested_at** | **DateTime** |  | 
**attestation_policy_version** | **string** |  | 
**policy_version** | **string** |  | 
**content_policy_version** | **string** |  | 
**recipient_policy_version** | **string** |  | 
**next_action_at** | **DateTime** |  | [optional] 
**started_at** | **DateTime** |  | [optional] 
**completed_at** | **DateTime** |  | [optional] 
**completion_code** | **string** |  | [optional] 
**version** | **int** |  | 
**created_at** | **DateTime** |  | 
**updated_at** | **DateTime** |  | 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



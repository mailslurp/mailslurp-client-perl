# MailSlurp::Object::DomainMonitorDto

## Load the model package
```perl
use MailSlurp::Object::DomainMonitorDto;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  | 
**user_id** | **string** |  | 
**domain** | **string** |  | 
**name** | **string** |  | [optional] 
**interval_seconds** | **int** |  | [optional] 
**enabled** | **boolean** |  | 
**scheduling_enabled** | **boolean** |  | 
**last_status** | **string** |  | [optional] 
**health_score** | **int** |  | [optional] 
**last_run_at** | **DateTime** |  | [optional] 
**next_run_at** | **DateTime** |  | [optional] 
**email_verification** | [**DomainMonitorEmailVerificationDto**](DomainMonitorEmailVerificationDto) |  | [optional] 
**created_at** | **DateTime** |  | 
**updated_at** | **DateTime** |  | 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



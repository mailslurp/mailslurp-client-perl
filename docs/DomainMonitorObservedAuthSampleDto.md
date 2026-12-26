# MailSlurp::Object::DomainMonitorObservedAuthSampleDto

## Load the model package
```perl
use MailSlurp::Object::DomainMonitorObservedAuthSampleDto;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  | 
**monitor_id** | **string** |  | 
**domain** | **string** |  | 
**recipient_address** | **string** |  | 
**source_message_id** | **string** |  | [optional] 
**message_id** | **string** |  | [optional] 
**from_address** | **string** |  | [optional] 
**from_domain** | **string** |  | [optional] 
**return_path** | **string** |  | [optional] 
**return_path_domain** | **string** |  | [optional] 
**spf_status** | **string** |  | 
**spf_evaluated_domain** | **string** |  | [optional] 
**spf_source_ip** | **string** |  | [optional] 
**dkim_status** | **string** |  | 
**dkim_signatures** | [**ARRAY[DomainMonitorDkimSignatureDto]**](DomainMonitorDkimSignatureDto) |  | 
**dmarc_status** | **string** |  | 
**dmarc_aligned_identifier** | **string** |  | [optional] 
**trusted_authentication_results_source** | **string** |  | [optional] 
**provider_hints** | **ARRAY[string]** |  | 
**accepted** | **boolean** |  | 
**validation_error** | **string** |  | [optional] 
**received_at** | **DateTime** |  | 
**created_at** | **DateTime** |  | 
**updated_at** | **DateTime** |  | 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



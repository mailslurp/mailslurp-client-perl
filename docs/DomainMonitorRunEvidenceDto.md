# MailSlurp::Object::DomainMonitorRunEvidenceDto

## Load the model package
```perl
use MailSlurp::Object::DomainMonitorRunEvidenceDto;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**score_version** | **string** |  | 
**score_scope** | **string** |  | 
**observed_message_received_at** | **DateTime** |  | [optional] 
**outbound_ip** | **string** |  | [optional] 
**outbound_ip_source** | **string** |  | [optional] 
**observed_dkim_selector** | **string** |  | [optional] 
**observed_spf_status** | **string** |  | [optional] 
**observed_dkim_status** | **string** |  | [optional] 
**observed_dmarc_status** | **string** |  | [optional] 
**blacklist** | [**CheckEmailBlacklistResults**](CheckEmailBlacklistResults) |  | [optional] 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



# MailSlurp::Object::PostmasterTrafficStatsDto

## Load the model package
```perl
use MailSlurp::Object::PostmasterTrafficStatsDto;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** |  | [optional] 
**domain** | **string** |  | 
**report_date** | **DateTime** |  | [optional] 
**user_reported_spam_ratio** | **double** |  | [optional] 
**domain_reputation** | **string** |  | [optional] 
**ip_reputations** | [**ARRAY[PostmasterIpReputationDto]**](PostmasterIpReputationDto) |  | 
**spf_success_ratio** | **double** |  | [optional] 
**dkim_success_ratio** | **double** |  | [optional] 
**dmarc_success_ratio** | **double** |  | [optional] 
**outbound_encryption_ratio** | **double** |  | [optional] 
**inbound_encryption_ratio** | **double** |  | [optional] 
**payload** | [**object**]() |  | 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



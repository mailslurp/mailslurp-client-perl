# MailSlurp::Object::CheckDomainMonitorResults

## Load the model package
```perl
use MailSlurp::Object::CheckDomainMonitorResults;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain** | **string** |  | 
**status** | **string** |  | 
**health_score** | **int** |  | 
**total_checks** | **int** |  | 
**passing_checks** | **int** |  | 
**failing_checks** | **int** |  | 
**spf_ok** | **boolean** |  | 
**dmarc_ok** | **boolean** |  | 
**dmarc_enforced** | **boolean** |  | 
**mx_ok** | **boolean** |  | 
**dkim_ok** | **boolean** |  | 
**bimi_ok** | **boolean** |  | 
**mta_sts_ok** | **boolean** |  | 
**tls_reporting_ok** | **boolean** |  | 
**blacklist_checked** | **boolean** |  | 
**blacklist_ok** | **boolean** |  | 
**blacklist_listed** | **boolean** |  | 
**insights** | **ARRAY[string]** |  | 
**error_message** | **string** |  | [optional] 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



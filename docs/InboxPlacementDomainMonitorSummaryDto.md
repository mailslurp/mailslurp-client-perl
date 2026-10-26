# MailSlurp::Object::InboxPlacementDomainMonitorSummaryDto

## Load the model package
```perl
use MailSlurp::Object::InboxPlacementDomainMonitorSummaryDto;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**state** | **string** | Sender-domain monitor state derived while analyzing an inbox placement run | 
**domain** | **string** |  | [optional] 
**provider_managed** | **boolean** |  | 
**source** | **string** | Source for an inbox-placement domain monitor summary | 
**status** | **string** |  | [optional] 
**health_score** | **int** |  | [optional] 
**total_checks** | **int** |  | [optional] 
**passing_checks** | **int** |  | [optional] 
**failing_checks** | **int** |  | [optional] 
**spf_ok** | **boolean** |  | [optional] 
**dmarc_ok** | **boolean** |  | [optional] 
**dmarc_enforced** | **boolean** |  | [optional] 
**mx_ok** | **boolean** |  | [optional] 
**dkim_ok** | **boolean** |  | [optional] 
**bimi_ok** | **boolean** |  | [optional] 
**mta_sts_ok** | **boolean** |  | [optional] 
**tls_reporting_ok** | **boolean** |  | [optional] 
**blacklist_checked** | **boolean** |  | 
**blacklist_ok** | **boolean** |  | 
**blacklist_listed** | **boolean** |  | 
**blacklist_status** | **string** |  | 
**observed_sending_ip** | **string** |  | [optional] 
**score_version** | **string** |  | 
**score_scope** | **string** |  | 
**insights** | **ARRAY[string]** |  | 
**error_message** | **string** |  | [optional] 
**monitor_id** | **string** |  | [optional] 
**run_id** | **string** |  | [optional] 
**checked_at** | **DateTime** |  | [optional] 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



# MailSlurp::Object::CreateTrackedEmailsResult

## Load the model package
```perl
use MailSlurp::Object::CreateTrackedEmailsResult;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**batch_id** | **string** |  | 
**tracking_host** | **string** |  | 
**links** | [**ARRAY[TrackedLinkDto]**](TrackedLinkDto) |  | 
**untracked_links** | [**ARRAY[UntrackedLinkDto]**](UntrackedLinkDto) |  | 
**html_template** | **string** | Template output only: HTML containing {{mailslurp_tracking_token}} | [optional] 
**text_template** | **string** |  | [optional] 
**emails** | [**ARRAY[CreatedTrackedEmailDto]**](CreatedTrackedEmailDto) |  | 
**usage** | [**EmailTrackingUsageDto**](EmailTrackingUsageDto) |  | [optional] 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



# MailSlurp::Object::DevicePreviewReviewSummaryDto

## Load the model package
```perl
use MailSlurp::Object::DevicePreviewReviewSummaryDto;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **string** |  | 
**status** | **string** |  | 
**latest** | [**DevicePreviewReviewDecisionDto**](DevicePreviewReviewDecisionDto) |  | [optional] 
**history** | [**ARRAY[DevicePreviewReviewDecisionDto]**](DevicePreviewReviewDecisionDto) |  | 
**resolved_ids** | **ARRAY[string]** | Requests marked resolved by the team | 
**dismissed_ids** | **ARRAY[string]** | Requests dismissed only by the current caller | 
**slack_updated** | **boolean** | False if the review was saved but Slack needs a retry | [optional] 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



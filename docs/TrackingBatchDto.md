# MailSlurp::Object::TrackingBatchDto

## Load the model package
```perl
use MailSlurp::Object::TrackingBatchDto;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  | 
**campaign** | **string** |  | [optional] 
**tags** | **ARRAY[string]** |  | 
**metadata** | **HASH[string,string]** |  | 
**subject** | **string** |  | [optional] 
**output** | **string** | How tracked HTML is returned | 
**track_opens** | **boolean** |  | 
**track_clicks** | **boolean** |  | 
**tracking_host** | **string** |  | 
**recipient_count** | **int** | Recipients when the batch was created, including any since deleted | 
**links** | [**ARRAY[TrackedLinkDto]**](TrackedLinkDto) |  | 
**html_template** | **string** | Instrumented HTML containing {{mailslurp_tracking_token}}, when HTML was given | [optional] 
**text_template** | **string** |  | [optional] 
**engagement** | [**TrackingSummaryRowDto**](TrackingSummaryRowDto) |  | 
**created_at** | **DateTime** |  | 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



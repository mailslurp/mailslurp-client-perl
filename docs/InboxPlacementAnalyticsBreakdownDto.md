# MailSlurp::Object::InboxPlacementAnalyticsBreakdownDto

## Load the model package
```perl
use MailSlurp::Object::InboxPlacementAnalyticsBreakdownDto;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**since** | **DateTime** |  | 
**before** | **DateTime** |  | 
**sender_domain** | **string** |  | [optional] 
**from_email** | **string** |  | [optional] 
**summary** | [**InboxPlacementAnalyticsSummaryDto**](InboxPlacementAnalyticsSummaryDto) |  | 
**folders** | [**ARRAY[InboxPlacementFolderBreakdownDto]**](InboxPlacementFolderBreakdownDto) |  | 
**providers** | [**ARRAY[InboxPlacementProviderBreakdownDto]**](InboxPlacementProviderBreakdownDto) |  | 
**sender_domains** | [**ARRAY[InboxPlacementSenderBreakdownDto]**](InboxPlacementSenderBreakdownDto) |  | 
**from_emails** | [**ARRAY[InboxPlacementSenderBreakdownDto]**](InboxPlacementSenderBreakdownDto) |  | 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



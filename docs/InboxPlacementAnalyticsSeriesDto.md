# MailSlurp::Object::InboxPlacementAnalyticsSeriesDto

## Load the model package
```perl
use MailSlurp::Object::InboxPlacementAnalyticsSeriesDto;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**since** | **DateTime** |  | 
**before** | **DateTime** |  | 
**bucket** | **string** |  | 
**group_by** | **string** |  | 
**sender_domain** | **string** |  | [optional] 
**from_email** | **string** |  | [optional] 
**summary** | [**InboxPlacementAnalyticsSummaryDto**](InboxPlacementAnalyticsSummaryDto) |  | 
**runs** | [**ARRAY[InboxPlacementAnalyticsRunDto]**](InboxPlacementAnalyticsRunDto) |  | 
**points** | [**ARRAY[InboxPlacementAnalyticsSeriesPointDto]**](InboxPlacementAnalyticsSeriesPointDto) |  | 
**groups** | [**ARRAY[InboxPlacementAnalyticsGroupSeriesDto]**](InboxPlacementAnalyticsGroupSeriesDto) |  | 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



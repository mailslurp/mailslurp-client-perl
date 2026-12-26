# MailSlurp::Object::InboxPlacementRemoteResultsDto

## Load the model package
```perl
use MailSlurp::Object::InboxPlacementRemoteResultsDto;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**test** | [**InboxPlacementRemoteTestSummaryDto**](InboxPlacementRemoteTestSummaryDto) |  | 
**deliverability** | [**InboxPlacementDeliverabilitySummaryDto**](InboxPlacementDeliverabilitySummaryDto) |  | 
**setup_analysis** | **HASH[string,string]** |  | 
**content_analysis** | **HASH[string,string]** |  | 
**analysis** | [**InboxPlacementAnalysisBundleDto**](InboxPlacementAnalysisBundleDto) |  | [optional] 
**provider_analysis** | [**InboxPlacementProviderAnalysisDto**](InboxPlacementProviderAnalysisDto) |  | [optional] 
**targets** | [**ARRAY[InboxPlacementTargetResultDto]**](InboxPlacementTargetResultDto) |  | 
**scores** | **ARRAY[HASH[string,string]]** |  | 
**share** | **HASH[string,string]** |  | [optional] 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



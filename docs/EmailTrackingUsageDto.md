# MailSlurp::Object::EmailTrackingUsageDto

## Load the model package
```perl
use MailSlurp::Object::EmailTrackingUsageDto;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**period_start** | **DateTime** |  | [optional] 
**period_end** | **DateTime** |  | [optional] 
**included** | **int** |  | 
**used** | **int** |  | 
**remaining_included** | **int** |  | 
**overage_enabled** | **boolean** | Whether tracked emails beyond the allowance are billed rather than refused | 
**overage_this_period** | **int** |  | 
**warning** | **string** | A warning at 80% and 100% of the allowance, and at 90% of a spend cap | [optional] 
**spend_cap** | [**TrackingSpendCapDto**](TrackingSpendCapDto) |  | [optional] 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



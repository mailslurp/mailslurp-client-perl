# MailSlurp::Object::TrackingSummaryRowDto

## Load the model package
```perl
use MailSlurp::Object::TrackingSummaryRowDto;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **string** | Campaign, tag, batch id or UTC day; null for emails without a campaign | [optional] 
**tracked** | **int** |  | 
**any_opened** | **int** | Opened by anything, including Apple privacy preloads and scanners | 
**human_opened** | **int** | Opened in a way that looks like a person | 
**clicked** | **int** | Clicked by something other than a security scanner | 
**replied** | **int** |  | 
**human_open_rate** | **double** |  | 
**click_rate** | **double** |  | 
**reply_rate** | **double** |  | 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



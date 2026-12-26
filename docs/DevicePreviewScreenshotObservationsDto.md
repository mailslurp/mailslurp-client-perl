# MailSlurp::Object::DevicePreviewScreenshotObservationsDto

## Load the model package
```perl
use MailSlurp::Object::DevicePreviewScreenshotObservationsDto;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**surface** | **string** | Captured surface, for example INBOX_LIST. | [optional] 
**identity_verified** | **boolean** | True when the captured row was matched to the test email before capture. | [optional] 
**identity_matched_by** | **string** |  | [optional] 
**captured_before_open** | **boolean** |  | [optional] 
**other_rows_masked** | **boolean** | True when other messages in the list were masked. | [optional] 
**target_row** | [**DevicePreviewRectDto**](DevicePreviewRectDto) |  | [optional] 
**row_text** | **string** | Text read from the email&#39;s row. | [optional] 
**text_source** | **string** | How rowText was read, for example ACCESSIBILITY. | [optional] 
**subject_visible_characters** | **int** |  | [optional] 
**preview_visible_characters** | **int** |  | [optional] 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



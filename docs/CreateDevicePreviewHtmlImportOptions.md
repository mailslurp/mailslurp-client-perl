# MailSlurp::Object::CreateDevicePreviewHtmlImportOptions

## Load the model package
```perl
use MailSlurp::Object::CreateDevicePreviewHtmlImportOptions;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**html** | **string** | HTML body to wrap into a minimal RFC822/MIME message before creating the device preview run. | 
**subject** | **string** | Optional email subject for the generated MIME. | [optional] 
**from** | **string** | Optional From address for the generated MIME. | [optional] 
**to** | **string** | Optional To address for the generated MIME. | [optional] 
**source_alias** | **string** | Optional source label to attach to the preview run. | [optional] 
**external_id** | **string** | Optional external source ID for correlating this import with another system. | [optional] 
**options** | [**CreateDevicePreviewOptions**](CreateDevicePreviewOptions) |  | [optional] 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



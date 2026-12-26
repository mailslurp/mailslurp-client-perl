# MailSlurp::Object::CreateDevicePreviewImportOptions

## Load the model package
```perl
use MailSlurp::Object::CreateDevicePreviewImportOptions;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**raw_email_base64** | **string** | Base64 encoded RFC822/MIME email contents. This should be the full raw email including headers and body, such as the bytes from an &#x60;.eml&#x60; file. | 
**source_alias** | **string** | Optional source label to attach to the preview run. | [optional] 
**external_id** | **string** | Optional external source ID for correlating this import with another system. | [optional] 
**options** | [**CreateDevicePreviewOptions**](CreateDevicePreviewOptions) |  | [optional] 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



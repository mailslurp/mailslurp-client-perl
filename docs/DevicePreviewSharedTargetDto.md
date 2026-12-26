# MailSlurp::Object::DevicePreviewSharedTargetDto

## Load the model package
```perl
use MailSlurp::Object::DevicePreviewSharedTargetDto;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  | 
**run_id** | **string** |  | 
**provider** | **string** |  | [optional] 
**client_profile** | **string** |  | [optional] 
**device_type** | **string** |  | [optional] 
**browser_family** | **string** |  | [optional] 
**platform** | **string** |  | [optional] 
**color_scheme** | **string** |  | [optional] 
**status** | **string** |  | [optional] 
**failure_code** | **string** |  | [optional] 
**primary_screenshot_id** | **string** |  | [optional] 
**created_at** | **DateTime** |  | 
**updated_at** | **DateTime** |  | 
**captures** | [**ARRAY[DevicePreviewTargetCaptureDto]**](DevicePreviewTargetCaptureDto) | Extra captures this run asked for on this target, such as the inbox list. Null when the run asked for none. | [optional] 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



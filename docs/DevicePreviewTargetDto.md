# MailSlurp::Object::DevicePreviewTargetDto

## Load the model package
```perl
use MailSlurp::Object::DevicePreviewTargetDto;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  | 
**run_id** | **string** |  | 
**credit_cost** | **int** |  | 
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
**captures** | [**ARRAY[DevicePreviewTargetCaptureDto]**](DevicePreviewTargetCaptureDto) | Extra captures for this target, such as the inbox list. Null when the run did not request any. The target status and primary screenshot always describe the opened email. | [optional] 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



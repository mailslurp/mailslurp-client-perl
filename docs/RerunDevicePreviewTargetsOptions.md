# MailSlurp::Object::RerunDevicePreviewTargetsOptions

## Load the model package
```perl
use MailSlurp::Object::RerunDevicePreviewTargetsOptions;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target_ids** | **ARRAY[string]** | Device preview target IDs to rerun within the existing run. Use target IDs from DevicePreviewRunResultsDto.targets. | 
**failed_only** | **boolean** | When true, only selected targets in failed terminal states are rerun. Set false to rerun any selected target; a target that already completed successfully uses its credit cost again. Defaults to true. | 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



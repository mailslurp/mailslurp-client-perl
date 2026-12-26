# MailSlurp::Object::DevicePreviewShareLinkDto

## Load the model package
```perl
use MailSlurp::Object::DevicePreviewShareLinkDto;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  | 
**run_id** | **string** |  | 
**token_prefix** | **string** |  | 
**token** | **string** | Raw share token. Only returned immediately after creation. | [optional] 
**share_url** | **string** | Public share URL with social preview metadata. Only returned when the raw token is available. | [optional] 
**label** | **string** |  | [optional] 
**expires_at** | **DateTime** |  | [optional] 
**revoked_at** | **DateTime** |  | [optional] 
**last_accessed_at** | **DateTime** |  | [optional] 
**access_count** | **int** |  | 
**created_at** | **DateTime** |  | 
**updated_at** | **DateTime** |  | 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



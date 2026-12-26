# MailSlurp::Object::DevicePreviewRunDto

## Load the model package
```perl
use MailSlurp::Object::DevicePreviewRunDto;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **string** |  | 
**email_id** | **string** |  | [optional] 
**source_type** | **string** |  | 
**source_inbox_id** | **string** |  | [optional] 
**source_alias** | **string** |  | [optional] 
**source_external_id** | **string** |  | [optional] 
**source_from** | **string** |  | [optional] 
**source_to** | **ARRAY[string]** |  | [optional] 
**source_subject** | **string** |  | [optional] 
**source_message_id** | **string** |  | [optional] 
**source_size_bytes** | **int** |  | [optional] 
**source_storage_provider** | **string** |  | [optional] 
**source_storage_bucket** | **string** |  | [optional] 
**source_storage_object_key** | **string** |  | [optional] 
**source_storage_region** | **string** |  | [optional] 
**source_storage_endpoint** | **string** |  | [optional] 
**source_storage_public_base_url** | **string** |  | [optional] 
**source_recipient_email_address** | **string** |  | [optional] 
**source_recipient_local_part** | **string** |  | [optional] 
**source_ingest_domain_id** | **string** |  | [optional] 
**source_profile_id** | **string** |  | [optional] 
**source_profile_local_part** | **string** |  | [optional] 
**source_profile_display_name** | **string** |  | [optional] 
**status** | **string** |  | 
**primary_screenshot_id** | **string** |  | [optional] 
**requested_providers** | **ARRAY[string]** |  | [optional] 
**imported_providers** | **ARRAY[string]** |  | [optional] 
**warnings** | **ARRAY[string]** |  | [optional] 
**provider_message_ids** | **HASH[string,string]** |  | [optional] 
**latest_error** | **string** | Latest run-level error, if the preview run was blocked or failed after creation. | [optional] 
**target_count** | **int** |  | 
**screenshot_count** | **int** |  | 
**created_at** | **DateTime** |  | 
**updated_at** | **DateTime** |  | 
**thumbnail** | [**DevicePreviewRunThumbnailDto**](DevicePreviewRunThumbnailDto) |  | [optional] 
**qa_bundle** | [**DevicePreviewQaBundleDto**](DevicePreviewQaBundleDto) |  | [optional] 
**included_runs_used** | **int** | Included whole runs used, when a run credit has settled. | [optional] 
**folder_id** | **string** |  | [optional] 
**capture** | [**DevicePreviewCaptureOptions**](DevicePreviewCaptureOptions) |  | [optional] 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



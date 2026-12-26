# MailSlurp::Object::SentEmailProjection

## Load the model package
```perl
use MailSlurp::Object::SentEmailProjection;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**from** | **string** |  | [optional] 
**id** | **string** |  | 
**thread_id** | **string** |  | [optional] 
**recipients** | [**EmailRecipients**](EmailRecipients) |  | [optional] 
**attachments** | **ARRAY[string]** |  | [optional] 
**subject** | **string** |  | [optional] 
**created_at** | **DateTime** |  | 
**user_id** | **string** |  | 
**inbox_id** | **string** |  | 
**to** | **ARRAY[string]** |  | [optional] 
**text_excerpt** | **string** |  | [optional] 
**body_excerpt** | **string** |  | [optional] 
**cc** | **ARRAY[string]** |  | [optional] 
**bcc** | **ARRAY[string]** |  | [optional] 
**message_id** | **string** |  | [optional] 
**in_reply_to** | **string** |  | [optional] 
**virtual_send** | **boolean** |  | 
**sender** | [**Sender**](Sender) |  | [optional] 
**body_md5_hash** | **string** |  | [optional] 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



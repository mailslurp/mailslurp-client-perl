# MailSlurp::Object::EmailProjection

## Load the model package
```perl
use MailSlurp::Object::EmailProjection;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**subject** | **string** |  | [optional] 
**from** | **string** |  | 
**id** | **string** |  | 
**thread_id** | **string** |  | [optional] 
**inbox_id** | **string** |  | 
**recipients** | [**EmailRecipients**](EmailRecipients) |  | [optional] 
**attachments** | **ARRAY[string]** |  | [optional] 
**read** | **boolean** |  | 
**text_excerpt** | **string** |  | [optional] 
**body_excerpt** | **string** |  | [optional] 
**to** | **ARRAY[string]** |  | 
**created_at** | **DateTime** |  | 
**cc** | **ARRAY[string]** |  | [optional] 
**bcc** | **ARRAY[string]** |  | [optional] 
**message_id** | **string** |  | [optional] 
**in_reply_to** | **string** |  | [optional] 
**favourite** | **boolean** |  | [optional] 
**size_bytes** | **int** |  | [optional] 
**sender** | [**Sender**](Sender) |  | [optional] 
**domain_id** | **string** |  | [optional] 
**body_part_content_types** | **ARRAY[string]** |  | [optional] 
**body_md5_hash** | **string** |  | [optional] 
**plus_address** | **string** |  | [optional] 
**imap_uid** | **int** |  | [optional] 
**team_access** | **boolean** |  | 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



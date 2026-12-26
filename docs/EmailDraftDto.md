# MailSlurp::Object::EmailDraftDto

## Load the model package
```perl
use MailSlurp::Object::EmailDraftDto;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | ID of the draft | 
**user_id** | **string** | User ID | 
**inbox_id** | **string** | Inbox ID the draft will send from | 
**to** | **ARRAY[string]** | Draft recipients | [optional] 
**cc** | **ARRAY[string]** | Draft CC recipients | [optional] 
**bcc** | **ARRAY[string]** | Draft BCC recipients | [optional] 
**from** | **string** | Draft sender | [optional] 
**sender** | [**Sender**](Sender) |  | [optional] 
**recipients** | [**EmailRecipients**](EmailRecipients) |  | [optional] 
**subject** | **string** | Draft subject | [optional] 
**body_excerpt** | **string** | Draft body preview | [optional] 
**text_excerpt** | **string** | Draft text preview | [optional] 
**attachments** | **ARRAY[string]** | Attachment IDs selected for the draft | [optional] 
**send_options** | [**SendEmailOptions**](SendEmailOptions) |  | 
**created_at** | **DateTime** | Draft creation time | 
**updated_at** | **DateTime** | Draft last update time | 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



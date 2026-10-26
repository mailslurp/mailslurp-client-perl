# MailSlurp::Object::InboxReplierDto

## Load the model package
```perl
use MailSlurp::Object::InboxReplierDto;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  | 
**inbox_id** | **string** |  | [optional] 
**name** | **string** |  | [optional] 
**field** | **string** |  | [optional] 
**match** | **string** |  | [optional] 
**reply_to** | **string** |  | [optional] 
**subject** | **string** |  | [optional] 
**from** | **string** |  | [optional] 
**charset** | **string** |  | [optional] 
**is_html** | **boolean** |  | 
**template_id** | **string** |  | [optional] 
**template_variables** | **HASH[string,object]** |  | [optional] 
**ignore_reply_to** | **boolean** |  | 
**active** | **boolean** | Whether the inbox replier is active | 
**created_at** | **DateTime** |  | 
**should** | **string** | Comparison mode for inbox automation matching. | [optional] 
**match_options** | [**InboxAutomationMatchOptions**](InboxAutomationMatchOptions) |  | [optional] 
**body** | **string** |  | [optional] 
**attachments** | **ARRAY[string]** |  | [optional] 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



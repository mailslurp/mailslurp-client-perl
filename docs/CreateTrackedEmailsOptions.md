# MailSlurp::Object::CreateTrackedEmailsOptions

## Load the model package
```perl
use MailSlurp::Object::CreateTrackedEmailsOptions;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**html** | **string** | Email HTML to instrument. Omit to receive tracking URLs only. | [optional] 
**text** | **string** | Optional plain-text part; its URLs are rewritten too | [optional] 
**subject** | **string** |  | [optional] 
**recipients** | [**ARRAY[TrackedEmailRecipientOptions]**](TrackedEmailRecipientOptions) |  | 
**campaign** | **string** |  | [optional] 
**tags** | **ARRAY[string]** |  | [optional] 
**metadata** | **HASH[string,string]** | Metadata returned on every event for every recipient | [optional] 
**track_opens** | **boolean** |  | [optional] [default to true]
**track_clicks** | **boolean** |  | [optional] [default to true]
**exclude_url_patterns** | **ARRAY[string]** | Glob patterns of URLs to leave untracked, for example *unsubscribe* | [optional] 
**output** | **string** | How tracked HTML is returned | [optional] [default to &#39;PER_RECIPIENT&#39;]
**inbox_id** | **string** | MailSlurp inbox that sends this email, for reply matching | [optional] 
**message_id** | **string** | RFC Message-ID the sender will use, for reply matching | [optional] 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



# MailSlurp::Object::InboxExistsDto

## Load the model package
```perl
use MailSlurp::Object::InboxExistsDto;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**exists** | **boolean** |  | 
**soft_bounce** | **boolean** | Inbox is full or simulating a soft bounce via inbox replier or rulesets | [optional] 
**hard_bounce** | **boolean** | Inbox is blocking receiving emails or simulating a hard bounce via inbox replier or rulesets | [optional] 
**simulation_action** | **string** | Selected SMTP bounce simulation action, if any | [optional] 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



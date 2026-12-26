# MailSlurp::Object::TrackingEventDto

## Load the model package
```perl
use MailSlurp::Object::TrackingEventDto;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**event_id** | **string** |  | 
**tracked_email_id** | **string** |  | 
**type** | **string** | OPEN or CLICK | 
**link_index** | **int** |  | [optional] 
**link_url** | **string** |  | [optional] 
**occurred_at** | **DateTime** |  | 
**classification** | **string** | HUMAN, APPLE_PRIVACY_PREFETCH, SECURITY_SCANNER, PREFETCH or UNKNOWN | 
**client** | **string** | GMAIL, APPLE_MAIL, OUTLOOK, YAHOO or OTHER | 
**human_likely** | **boolean** | Opens are signals, not proof: true when the event looks like a person | 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



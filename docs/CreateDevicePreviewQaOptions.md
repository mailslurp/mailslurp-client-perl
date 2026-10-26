# MailSlurp::Object::CreateDevicePreviewQaOptions

## Load the model package
```perl
use MailSlurp::Object::CreateDevicePreviewQaOptions;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**email_audit** | **boolean** | Run and persist an email content audit alongside the device preview run. | [optional] 
**domain_monitor** | **boolean** | Create or reuse a manual domain monitor for the sender domain and run it alongside the device preview run. | [optional] 
**sender_domain** | **string** | Sender domain to use for domain monitor QA when the source email does not include a real From domain, such as HTML imports. | [optional] 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



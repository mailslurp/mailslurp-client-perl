# MailSlurp::Object::CreatePublicSpamTestOptions

## Load the model package
```perl
use MailSlurp::Object::CreatePublicSpamTestOptions;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**from_email** | **string** | Optional sender email address. If provided, MailSlurp will also derive senderDomain for compatibility with inbox placement service versions that still expect it. | [optional] 
**sender_domain** | **string** | Optional sender domain. If omitted and fromEmail is provided, MailSlurp derives it automatically. | [optional] 
**requested_segment** | **string** | Requested seed cohort for the placement test. | 
**address_format** | **string** | Address export format for the returned seed addresses. | 
**captcha_token** | **string** | Optional captcha token when captcha protection is enabled. | [optional] 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



# MailSlurp::Object::UserDto

## Load the model package
```perl
use MailSlurp::Object::UserDto;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  | 
**api_key** | **string** | Deprecate api key use entity instead | 
**email_address** | **string** |  | 
**email_address_md5** | **string** |  | 
**created** | **DateTime** |  | [optional] 
**user_type** | **string** |  | [optional] 
**organization** | **string** | Does user belong to an organization | [optional] 
**verified** | **string** | Has user accepted an organization invite | [optional] 
**has_password** | **boolean** |  | 
**is_frozen** | **boolean** |  | 
**frozen_message** | **string** |  | [optional] 
**add_new_contacts** | **boolean** |  | [optional] 
**sso_provider** | **string** |  | [optional] 
**customer_id** | **string** |  | [optional] 
**has_onboarded** | **boolean** |  | [optional] 
**imap_username** | **string** |  | [optional] 
**imap_password** | **string** |  | [optional] 
**smtp_username** | **string** |  | [optional] 
**smtp_password** | **string** |  | [optional] 
**charge_pending** | **boolean** |  | [optional] 
**enable_sms** | **boolean** |  | [optional] 
**vendor_email_address** | **string** |  | [optional] 
**unsubscribed** | **boolean** |  | [optional] 
**api_access_token** | [**TemporaryAccessKeyDto**](TemporaryAccessKeyDto) |  | [optional] 
**phone_number** | **string** |  | [optional] 
**verified_phone** | **string** | Has user accepted an organization invite | [optional] 
**account_region** | **string** | Default account region | [optional] 
**name** | **string** | User display name | [optional] 
**access_link_send_result** | [**AccessLinkSendResultDto**](AccessLinkSendResultDto) |  | [optional] 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



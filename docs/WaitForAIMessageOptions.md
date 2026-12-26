# MailSlurp::Object::WaitForAIMessageOptions

## Load the model package
```perl
use MailSlurp::Object::WaitForAIMessageOptions;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scope** | [**AIMessageScope**](AIMessageScope) |  | 
**since** | **DateTime** |  | 
**timeout** | **int** |  | 
**before** | **DateTime** |  | [optional] 
**unread_only** | **boolean** |  | 
**sort_direction** | **string** |  | 
**match** | [**AIMessageMatchOptions**](AIMessageMatchOptions) |  | [optional] 
**email_match_options** | [**MatchOptions**](MatchOptions) |  | [optional] 
**sms_match_options** | [**SmsMatchOptions**](SmsMatchOptions) |  | [optional] 
**assertions** | [**ARRAY[AIMessageAssertion]**](AIMessageAssertion) |  | 
**output_schema** | [**StructuredOutputSchema**](StructuredOutputSchema) |  | [optional] 
**transform_id** | **string** |  | [optional] 
**instructions** | **string** |  | [optional] 
**ai_options** | [**AIMessageAIOptions**](AIMessageAIOptions) |  | 
**extraction_preset** | **string** | Built-in extraction schema. OTP_CODE returns data.code as a verbatim string, preserving leading zeros and letter case. Missing or equally eligible codes are INCONCLUSIVE. | [optional] 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



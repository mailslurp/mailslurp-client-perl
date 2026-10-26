# MailSlurp::Object::AIMessageExpectation

## Load the model package
```perl
use MailSlurp::Object::AIMessageExpectation;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  | 
**scope** | [**AIMessageScope**](AIMessageScope) |  | 
**match** | [**AIMessageMatchOptions**](AIMessageMatchOptions) |  | [optional] 
**email_match_options** | [**MatchOptions**](MatchOptions) |  | [optional] 
**sms_match_options** | [**SmsMatchOptions**](SmsMatchOptions) |  | [optional] 
**assertions** | [**ARRAY[AIMessageAssertion]**](AIMessageAssertion) |  | 
**output_schema** | [**StructuredOutputSchema**](StructuredOutputSchema) |  | [optional] 
**transform_id** | **string** |  | [optional] 
**instructions** | **string** |  | [optional] 
**extraction_preset** | **string** | Built-in extraction schema. OTP_CODE returns data.code as a verbatim string, preserving leading zeros and letter case. Missing or equally eligible codes are INCONCLUSIVE. | [optional] 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



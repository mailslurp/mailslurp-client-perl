# MailSlurp::Object::ExtractAIMessageOptions

## Load the model package
```perl
use MailSlurp::Object::ExtractAIMessageOptions;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | [**AIMessageReference**](AIMessageReference) |  | 
**output_schema** | [**StructuredOutputSchema**](StructuredOutputSchema) |  | [optional] 
**transform_id** | **string** |  | [optional] 
**instructions** | **string** |  | [optional] 
**timeout** | **int** |  | 
**ai_options** | [**AIMessageAIOptions**](AIMessageAIOptions) |  | 
**extraction_preset** | **string** | Built-in extraction schema. OTP_CODE returns data.code as a verbatim string, preserving leading zeros and letter case. Missing or equally eligible codes are INCONCLUSIVE. | [optional] 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



# MailSlurp::Object::AIMessageResult

## Load the model package
```perl
use MailSlurp::Object::AIMessageResult;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**evaluation_id** | **string** |  | 
**status** | **string** |  | 
**summary** | **string** |  | 
**model** | [**AIMessageModelDto**](AIMessageModelDto) |  | 
**usage** | [**AIMessageUsage**](AIMessageUsage) |  | 
**elapsed_ms** | **int** |  | 
**message** | [**AIMessageReference**](AIMessageReference) |  | [optional] 
**email** | [**Email**](Email) |  | [optional] 
**sms** | [**SmsDto**](SmsDto) |  | [optional] 
**match** | [**AIMessageMatchResult**](AIMessageMatchResult) |  | [optional] 
**assertion_status** | **string** |  | [optional] 
**assertions** | [**ARRAY[AIMessageAssertionResult]**](AIMessageAssertionResult) |  | 
**data** | [**object**]() | Extracted JSON value conforming to the requested schema or extraction preset. Null when extraction is inconclusive or unavailable. | [optional] 
**extraction_evidence** | **HASH[string,ARRAY[AIMessageEvidence]]** |  | 
**candidates** | [**ARRAY[AIMessageCandidateResult]**](AIMessageCandidateResult) |  | 
**extraction_reason** | **string** | Explanation when extraction is inconclusive. May contain a model-reported explanation of missing or ambiguous fields, or a server evidence-validation failure. Diagnostic text, not a stable machine-readable status. | [optional] 
**successful** | **boolean** | True only when all requested work succeeded. Assert this in tests and use summary as the assertion failure message. | [readonly] 
**failed_assertion_ids** | **ARRAY[string]** |  | [readonly] 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



# MailSlurp::Object::EmailAuditAnalysisResult

## Load the model package
```perl
use MailSlurp::Object::EmailAuditAnalysisResult;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**content_review** | [**ARRAY[EmailAuditCheck]**](EmailAuditCheck) | Versioned static accessibility, unresolved template, and compliance review checks. Null on historical audits that did not run these checks. | [optional] 
**status** | **string** | Health status for a one-shot email audit | 
**health_score** | **int** |  | 
**total_checks** | **int** |  | 
**passing_checks** | **int** |  | 
**failing_checks** | **int** |  | 
**detected_links** | **int** |  | 
**checked_links** | **int** |  | 
**detected_images** | **int** |  | 
**checked_images** | **int** |  | 
**link_issue_count** | **int** |  | 
**image_issue_count** | **int** |  | 
**spelling_issue_count** | **int** |  | 
**broken_links** | [**ARRAY[EmailAuditUrlIssue]**](EmailAuditUrlIssue) | Links a reader can&#39;t open, including placeholder links that go nowhere. Each occurrence is listed. | 
**broken_images** | [**ARRAY[EmailAuditUrlIssue]**](EmailAuditUrlIssue) | Images that won&#39;t load. Each occurrence is listed. | 
**spelling_issues** | [**ARRAY[EmailAuditSpellingIssue]**](EmailAuditSpellingIssue) |  | 
**unchecked_links** | [**ARRAY[EmailAuditUrlIssue]**](EmailAuditUrlIssue) | Links that weren&#39;t requested, or whose site refused or didn&#39;t answer the check, with the reason. They are not counted as broken. Each occurrence is listed. | 
**unchecked_images** | [**ARRAY[EmailAuditUrlIssue]**](EmailAuditUrlIssue) | Images that weren&#39;t requested, or whose server refused or didn&#39;t answer the check, with the reason. They are not counted as broken. | 
**compatibility_warning_count** | **int** |  | 
**compatibility_not_supported_count** | **int** |  | 
**compatibility_unknown_count** | **int** |  | 
**feature_support** | [**EmailFeatureSupportResult**](EmailFeatureSupportResult) |  | [optional] 
**html_error_count** | **int** |  | 
**html_warning_count** | **int** |  | 
**html_info_count** | **int** |  | 
**html_validation** | [**HTMLValidationResult**](HTMLValidationResult) |  | [optional] 
**reputation_failure_count** | **int** |  | 
**attachment_mention_issue_count** | **int** |  | 
**external_check_skipped_count** | **int** |  | 
**insights** | **ARRAY[string]** |  | 
**error_message** | **string** |  | [optional] 
**spam_verdict** | **string** | Spam verdict supplied by the source mail receiver | [optional] 
**virus_verdict** | **string** | Virus verdict supplied by the source mail receiver | [optional] 
**spf_verdict** | **string** | SPF verdict supplied by the source mail receiver | [optional] 
**dkim_verdict** | **string** | DKIM verdict supplied by the source mail receiver | [optional] 
**dmarc_verdict** | **string** | DMARC verdict supplied by the source mail receiver | [optional] 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



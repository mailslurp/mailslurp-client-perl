# MailSlurp::Object::AgentConversationQueueItemDto

## Load the model package
```perl
use MailSlurp::Object::AgentConversationQueueItemDto;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**conversation_id** | **string** |  | 
**thread_id** | **string** |  | 
**inbox_id** | **string** |  | 
**subject** | **string** |  | [optional] 
**customer** | **string** |  | [optional] 
**last_sender** | **string** |  | [optional] 
**last_excerpt** | **string** |  | [optional] 
**latest_message_direction** | **string** |  | 
**latest_email_id** | **string** |  | [optional] 
**latest_received_email_id** | **string** |  | [optional] 
**latest_sent_email_id** | **string** |  | [optional] 
**message_count** | **int** |  | 
**unread_count** | **int** |  | 
**has_attachments** | **boolean** |  | 
**created_at** | **DateTime** |  | 
**last_message_at** | **DateTime** |  | 
**projected_at** | **DateTime** |  | 
**version** | **int** |  | 
**workflow_state** | **string** |  | 
**outcome** | **string** |  | [optional] 
**review_status** | **string** |  | 
**requires_human_review** | **boolean** |  | 
**needs_operational_attention** | **boolean** |  | 
**claim** | [**AgentConversationClaimDto**](AgentConversationClaimDto) |  | [optional] 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



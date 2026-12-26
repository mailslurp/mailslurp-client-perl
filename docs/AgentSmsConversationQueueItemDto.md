# MailSlurp::Object::AgentSmsConversationQueueItemDto

## Load the model package
```perl
use MailSlurp::Object::AgentSmsConversationQueueItemDto;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**conversation_id** | **string** |  | 
**phone_number_id** | **string** |  | 
**phone_number** | **string** |  | [optional] 
**other_phone_number** | **string** |  | 
**last_body** | **string** |  | [optional] 
**latest_message_direction** | **string** |  | 
**latest_message_id** | **string** |  | [optional] 
**latest_received_sms_id** | **string** |  | [optional] 
**latest_sent_sms_id** | **string** |  | [optional] 
**message_count** | **int** |  | 
**unread_count** | **int** |  | 
**has_media** | **boolean** |  | 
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



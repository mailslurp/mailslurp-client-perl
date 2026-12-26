# MailSlurp::AgentControllerApi

## Load the API package
```perl
use MailSlurp::Object::AgentControllerApi;
```

All URIs are relative to *https://api.mailslurp.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**agent_acquire_conversation_claim**](AgentControllerApi#agent_acquire_conversation_claim) | **POST** /agent/conversations/{conversationId}/claims | Acquire a renewable conversation claim
[**agent_add_conversation_note**](AgentControllerApi#agent_add_conversation_note) | **POST** /agent/conversations/{conversationId}/notes | Add an internal conversation note
[**agent_add_sms_note**](AgentControllerApi#agent_add_sms_note) | **POST** /agent/sms-conversations/{conversationId}/notes | Add an internal SMS conversation note
[**agent_check_inbox_send_policy**](AgentControllerApi#agent_check_inbox_send_policy) | **POST** /agent/inboxes/{inboxId}/send-policy/check | Check whether sending rules allow recipients
[**agent_claim_sms_conversation**](AgentControllerApi#agent_claim_sms_conversation) | **POST** /agent/sms-conversations/{conversationId}/claims | Acquire an SMS conversation claim
[**agent_complete_work_item**](AgentControllerApi#agent_complete_work_item) | **POST** /agent/work-items/{conversationId}/complete | Complete a work item with an idempotent reply
[**agent_create_email_draft**](AgentControllerApi#agent_create_email_draft) | **POST** /agent/inboxes/{inboxId}/drafts | Create a scoped email draft for an agent
[**agent_create_inbox**](AgentControllerApi#agent_create_inbox) | **POST** /agent/inboxes | Create an inbox with an account-wide inbox-manager connection
[**agent_create_reply_draft**](AgentControllerApi#agent_create_reply_draft) | **POST** /agent/emails/{emailId}/reply-draft | Create a correctly threaded reply draft
[**agent_create_totp_device_for_base32_secret_key**](AgentControllerApi#agent_create_totp_device_for_base32_secret_key) | **POST** /agent/totp/devices/base32-secret-key | Create an agent-managed TOTP device from a base32 secret key
[**agent_create_totp_device_for_custom**](AgentControllerApi#agent_create_totp_device_for_custom) | **POST** /agent/totp/devices/custom | Create an agent-managed TOTP device from custom options
[**agent_create_totp_device_for_otp_auth_url**](AgentControllerApi#agent_create_totp_device_for_otp_auth_url) | **POST** /agent/totp/devices/otp-auth-url | Create an agent-managed TOTP device from an OTP Auth URL
[**agent_defer_work_item**](AgentControllerApi#agent_defer_work_item) | **POST** /agent/work-items/{conversationId}/defer | Defer a work item to human review
[**agent_delete_email_draft**](AgentControllerApi#agent_delete_email_draft) | **DELETE** /agent/inboxes/{inboxId}/drafts/{draftId} | Delete a scoped email draft for an agent
[**agent_delete_totp_device**](AgentControllerApi#agent_delete_totp_device) | **DELETE** /agent/totp/devices/{id} | Delete an agent-managed TOTP device
[**agent_extract_email_attachment_text**](AgentControllerApi#agent_extract_email_attachment_text) | **POST** /agent/emails/{emailId}/attachments/{attachmentId}/text | Extract text from a scoped email attachment for an agent
[**agent_generate_totp_device_code**](AgentControllerApi#agent_generate_totp_device_code) | **GET** /agent/totp/devices/{id}/code | Generate a code for an agent-managed TOTP device
[**agent_get_capabilities**](AgentControllerApi#agent_get_capabilities) | **GET** /agent/capabilities | Discover this agent connection&#39;s capabilities
[**agent_get_conversation_v2**](AgentControllerApi#agent_get_conversation_v2) | **GET** /agent/conversations/{conversationId} | Get one scoped conversation
[**agent_get_email**](AgentControllerApi#agent_get_email) | **GET** /agent/emails/{emailId} | Get scoped hydrated email for an agent
[**agent_get_email_draft**](AgentControllerApi#agent_get_email_draft) | **GET** /agent/inboxes/{inboxId}/drafts/{draftId} | Get a scoped email draft for an agent
[**agent_get_email_summary**](AgentControllerApi#agent_get_email_summary) | **GET** /agent/emails/{emailId}/summary | Get scoped email summary for an agent
[**agent_get_email_thread**](AgentControllerApi#agent_get_email_thread) | **GET** /agent/emails/{emailId}/thread | Get a scoped email thread for an agent
[**agent_get_latest_inbox_email**](AgentControllerApi#agent_get_latest_inbox_email) | **GET** /agent/inboxes/{inboxId}/emails/latest | Get latest scoped inbox email for an agent
[**agent_get_next_work_item**](AgentControllerApi#agent_get_next_work_item) | **POST** /agent/work-items/next | Claim the next conversation work item
[**agent_get_phone_message_thread_items**](AgentControllerApi#agent_get_phone_message_thread_items) | **GET** /agent/phone-numbers/{phoneNumberId}/message-threads/{otherPhoneNumber} | List SMS thread messages
[**agent_get_phone_message_threads**](AgentControllerApi#agent_get_phone_message_threads) | **GET** /agent/phone-numbers/{phoneNumberId}/message-threads | List SMS threads
[**agent_get_phone_number**](AgentControllerApi#agent_get_phone_number) | **GET** /agent/phone-numbers/{phoneNumberId} | Get an assigned phone number
[**agent_get_phone_numbers**](AgentControllerApi#agent_get_phone_numbers) | **GET** /agent/phone-numbers | List assigned phone numbers
[**agent_get_received_sms_message**](AgentControllerApi#agent_get_received_sms_message) | **GET** /agent/phone-numbers/{phoneNumberId}/sms/{smsId} | Get received SMS
[**agent_get_received_sms_messages**](AgentControllerApi#agent_get_received_sms_messages) | **GET** /agent/phone-numbers/{phoneNumberId}/sms | List received SMS for an assigned phone number
[**agent_get_sent_sms_message**](AgentControllerApi#agent_get_sent_sms_message) | **GET** /agent/phone-numbers/{phoneNumberId}/sms/sent/{sentSmsId} | Get sent SMS
[**agent_get_sent_sms_messages**](AgentControllerApi#agent_get_sent_sms_messages) | **GET** /agent/phone-numbers/{phoneNumberId}/sms/sent | List sent SMS for an assigned phone number
[**agent_get_sms_conversation**](AgentControllerApi#agent_get_sms_conversation) | **GET** /agent/sms-conversations/{conversationId} | Get one SMS conversation
[**agent_get_totp_device**](AgentControllerApi#agent_get_totp_device) | **GET** /agent/totp/devices/{id} | Get an agent-accessible TOTP device
[**agent_get_totp_device_by**](AgentControllerApi#agent_get_totp_device_by) | **GET** /agent/totp/devices/by | Find an agent-accessible TOTP device by name, issuer, or username
[**agent_get_totp_devices**](AgentControllerApi#agent_get_totp_devices) | **GET** /agent/totp/devices | List agent-accessible TOTP devices
[**agent_list_accessible_inboxes**](AgentControllerApi#agent_list_accessible_inboxes) | **GET** /agent/inboxes | List inboxes accessible to an agent
[**agent_list_automation_events**](AgentControllerApi#agent_list_automation_events) | **GET** /agent/events | Read durable scoped automation events
[**agent_list_conversations_v2**](AgentControllerApi#agent_list_conversations_v2) | **GET** /agent/conversations | List active conversations with an opaque keyset cursor
[**agent_list_email_attachments**](AgentControllerApi#agent_list_email_attachments) | **GET** /agent/emails/{emailId}/attachments | List attachments on a scoped email for an agent
[**agent_list_email_drafts**](AgentControllerApi#agent_list_email_drafts) | **GET** /agent/inboxes/{inboxId}/drafts | List scoped email drafts for an agent
[**agent_list_inbox_emails**](AgentControllerApi#agent_list_inbox_emails) | **GET** /agent/inboxes/{inboxId}/emails | List scoped inbox emails for an agent
[**agent_list_inbox_threads**](AgentControllerApi#agent_list_inbox_threads) | **GET** /agent/inboxes/{inboxId}/threads | List scoped inbox threads for an agent
[**agent_list_sms_conversations**](AgentControllerApi#agent_list_sms_conversations) | **GET** /agent/sms-conversations | List active SMS conversations
[**agent_prepare_work_item_reply**](AgentControllerApi#agent_prepare_work_item_reply) | **POST** /agent/work-items/{conversationId}/prepare-reply | Prepare a guarded reply draft
[**agent_release_conversation_claim**](AgentControllerApi#agent_release_conversation_claim) | **DELETE** /agent/conversations/{conversationId}/claims/{claimId} | Release a conversation claim
[**agent_release_sms_claim**](AgentControllerApi#agent_release_sms_claim) | **DELETE** /agent/sms-conversations/{conversationId}/claims/{claimId} | Release an SMS conversation claim
[**agent_renew_conversation_claim**](AgentControllerApi#agent_renew_conversation_claim) | **PUT** /agent/conversations/{conversationId}/claims/{claimId} | Renew a conversation claim
[**agent_renew_sms_claim**](AgentControllerApi#agent_renew_sms_claim) | **PUT** /agent/sms-conversations/{conversationId}/claims/{claimId} | Renew an SMS conversation claim
[**agent_reply_to_email**](AgentControllerApi#agent_reply_to_email) | **POST** /agent/emails/{emailId}/reply | Reply to a scoped email as an agent
[**agent_reply_to_sms**](AgentControllerApi#agent_reply_to_sms) | **POST** /agent/phone-numbers/{phoneNumberId}/sms/{smsId}/reply | Reply to received SMS
[**agent_report_worker_heartbeat**](AgentControllerApi#agent_report_worker_heartbeat) | **POST** /agent/runtime/heartbeat | Report a worker heartbeat
[**agent_request_conversation_handoff**](AgentControllerApi#agent_request_conversation_handoff) | **POST** /agent/conversations/{conversationId}/handoffs | Request human review for a conversation
[**agent_request_sms_handoff**](AgentControllerApi#agent_request_sms_handoff) | **POST** /agent/sms-conversations/{conversationId}/handoffs | Request human review for an SMS conversation
[**agent_search_inbox_emails**](AgentControllerApi#agent_search_inbox_emails) | **POST** /agent/inboxes/{inboxId}/emails/search | Search scoped inbox emails for an agent
[**agent_send_email_draft**](AgentControllerApi#agent_send_email_draft) | **POST** /agent/inboxes/{inboxId}/drafts/{draftId}/send | Send a scoped email draft for an agent
[**agent_send_sms**](AgentControllerApi#agent_send_sms) | **POST** /agent/phone-numbers/{phoneNumberId}/sms | Send SMS from an assigned phone number
[**agent_update_email_draft**](AgentControllerApi#agent_update_email_draft) | **PATCH** /agent/inboxes/{inboxId}/drafts/{draftId} | Update a scoped email draft for an agent
[**agent_update_inbox**](AgentControllerApi#agent_update_inbox) | **PATCH** /agent/inboxes/{inboxId} | Update an inbox visible to an inbox-manager connection
[**agent_update_totp_device**](AgentControllerApi#agent_update_totp_device) | **PUT** /agent/totp/devices/{id} | Update an agent-managed TOTP device


# **agent_acquire_conversation_claim**
> AgentConversationClaimDto agent_acquire_conversation_claim(conversation_id => $conversation_id, acquire_agent_conversation_claim_options => $acquire_agent_conversation_claim_options)

Acquire a renewable conversation claim

Atomically leases a conversation to one worker. A conflict means another unexpired worker owns it. Use expectedVersion to reject work selected from stale context.

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $conversation_id = null; # string | 
my $acquire_agent_conversation_claim_options = MailSlurp::Object::AcquireAgentConversationClaimOptions->new(); # AcquireAgentConversationClaimOptions | 

eval { 
    my $result = $api_instance->agent_acquire_conversation_claim(conversation_id => $conversation_id, acquire_agent_conversation_claim_options => $acquire_agent_conversation_claim_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_acquire_conversation_claim: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **conversation_id** | [**string**]()|  | 
 **acquire_agent_conversation_claim_options** | [**AcquireAgentConversationClaimOptions**](AcquireAgentConversationClaimOptions)|  | 

### Return type

[**AgentConversationClaimDto**](AgentConversationClaimDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_add_conversation_note**
> AgentConversationNoteDto agent_add_conversation_note(conversation_id => $conversation_id, create_agent_conversation_note_options => $create_agent_conversation_note_options)

Add an internal conversation note

Adds agent/operator collaboration context without sending any email to the customer.

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $conversation_id = null; # string | 
my $create_agent_conversation_note_options = MailSlurp::Object::CreateAgentConversationNoteOptions->new(); # CreateAgentConversationNoteOptions | 

eval { 
    my $result = $api_instance->agent_add_conversation_note(conversation_id => $conversation_id, create_agent_conversation_note_options => $create_agent_conversation_note_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_add_conversation_note: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **conversation_id** | [**string**]()|  | 
 **create_agent_conversation_note_options** | [**CreateAgentConversationNoteOptions**](CreateAgentConversationNoteOptions)|  | 

### Return type

[**AgentConversationNoteDto**](AgentConversationNoteDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_add_sms_note**
> AgentConversationNoteDto agent_add_sms_note(conversation_id => $conversation_id, create_agent_sms_conversation_note_options => $create_agent_sms_conversation_note_options)

Add an internal SMS conversation note

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $conversation_id = null; # string | 
my $create_agent_sms_conversation_note_options = MailSlurp::Object::CreateAgentSmsConversationNoteOptions->new(); # CreateAgentSmsConversationNoteOptions | 

eval { 
    my $result = $api_instance->agent_add_sms_note(conversation_id => $conversation_id, create_agent_sms_conversation_note_options => $create_agent_sms_conversation_note_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_add_sms_note: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **conversation_id** | [**string**]()|  | 
 **create_agent_sms_conversation_note_options** | [**CreateAgentSmsConversationNoteOptions**](CreateAgentSmsConversationNoteOptions)|  | 

### Return type

[**AgentConversationNoteDto**](AgentConversationNoteDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_check_inbox_send_policy**
> AgentInboxSendPolicyDto agent_check_inbox_send_policy(inbox_id => $inbox_id, agent_inbox_send_policy_check_options => $agent_inbox_send_policy_check_options)

Check whether sending rules allow recipients

Evaluates effective inbox and account sending rules before an agent creates a send action. A blocked result includes the operator recovery route.

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $inbox_id = null; # string | 
my $agent_inbox_send_policy_check_options = MailSlurp::Object::AgentInboxSendPolicyCheckOptions->new(); # AgentInboxSendPolicyCheckOptions | 

eval { 
    my $result = $api_instance->agent_check_inbox_send_policy(inbox_id => $inbox_id, agent_inbox_send_policy_check_options => $agent_inbox_send_policy_check_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_check_inbox_send_policy: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **inbox_id** | [**string**]()|  | 
 **agent_inbox_send_policy_check_options** | [**AgentInboxSendPolicyCheckOptions**](AgentInboxSendPolicyCheckOptions)|  | 

### Return type

[**AgentInboxSendPolicyDto**](AgentInboxSendPolicyDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_claim_sms_conversation**
> AgentConversationClaimDto agent_claim_sms_conversation(conversation_id => $conversation_id, acquire_agent_conversation_claim_options => $acquire_agent_conversation_claim_options)

Acquire an SMS conversation claim

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $conversation_id = null; # string | 
my $acquire_agent_conversation_claim_options = MailSlurp::Object::AcquireAgentConversationClaimOptions->new(); # AcquireAgentConversationClaimOptions | 

eval { 
    my $result = $api_instance->agent_claim_sms_conversation(conversation_id => $conversation_id, acquire_agent_conversation_claim_options => $acquire_agent_conversation_claim_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_claim_sms_conversation: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **conversation_id** | [**string**]()|  | 
 **acquire_agent_conversation_claim_options** | [**AcquireAgentConversationClaimOptions**](AcquireAgentConversationClaimOptions)|  | 

### Return type

[**AgentConversationClaimDto**](AgentConversationClaimDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_complete_work_item**
> AgentCompletedWorkItemDto agent_complete_work_item(conversation_id => $conversation_id, complete_agent_work_item_options => $complete_agent_work_item_options)

Complete a work item with an idempotent reply

Revalidates conversation freshness, sends one threaded reply with an idempotency key, and releases the supplied claim only after the send succeeds.

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $conversation_id = null; # string | 
my $complete_agent_work_item_options = MailSlurp::Object::CompleteAgentWorkItemOptions->new(); # CompleteAgentWorkItemOptions | 

eval { 
    my $result = $api_instance->agent_complete_work_item(conversation_id => $conversation_id, complete_agent_work_item_options => $complete_agent_work_item_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_complete_work_item: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **conversation_id** | [**string**]()|  | 
 **complete_agent_work_item_options** | [**CompleteAgentWorkItemOptions**](CompleteAgentWorkItemOptions)|  | 

### Return type

[**AgentCompletedWorkItemDto**](AgentCompletedWorkItemDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_create_email_draft**
> EmailDraftDto agent_create_email_draft(inbox_id => $inbox_id, send_email_options => $send_email_options, source_email_id => $source_email_id)

Create a scoped email draft for an agent

Creates a saved draft in the path inbox using the same SendEmailOptions shape as sending, without sending the email.

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $inbox_id = null; # string | ID of inbox to save the draft against
my $send_email_options = MailSlurp::Object::SendEmailOptions->new(); # SendEmailOptions | 
my $source_email_id = null; # string | Optional source email this draft responds to. When supplied, MailSlurp links the draft and later draft actions to that conversation.

eval { 
    my $result = $api_instance->agent_create_email_draft(inbox_id => $inbox_id, send_email_options => $send_email_options, source_email_id => $source_email_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_create_email_draft: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **inbox_id** | [**string**]()| ID of inbox to save the draft against | 
 **send_email_options** | [**SendEmailOptions**](SendEmailOptions)|  | 
 **source_email_id** | [**string**]()| Optional source email this draft responds to. When supplied, MailSlurp links the draft and later draft actions to that conversation. | [optional] 

### Return type

[**EmailDraftDto**](EmailDraftDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_create_inbox**
> InboxDto agent_create_inbox(create_inbox_dto => $create_inbox_dto)

Create an inbox with an account-wide inbox-manager connection

Creates an inbox without changing this agent connection's scopes. Account-wide scope is required so the new inbox is already covered.

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $create_inbox_dto = MailSlurp::Object::CreateInboxDto->new(); # CreateInboxDto | 

eval { 
    my $result = $api_instance->agent_create_inbox(create_inbox_dto => $create_inbox_dto);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_create_inbox: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_inbox_dto** | [**CreateInboxDto**](CreateInboxDto)|  | 

### Return type

[**InboxDto**](InboxDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_create_reply_draft**
> EmailDraftDto agent_create_reply_draft(email_id => $email_id, reply_to_email_options => $reply_to_email_options)

Create a correctly threaded reply draft

Builds the same recipients and RFC In-Reply-To/References headers as immediate reply, saves them as a draft, and preserves the required threading headers across later agent draft updates.

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | 
my $reply_to_email_options = MailSlurp::Object::ReplyToEmailOptions->new(); # ReplyToEmailOptions | 

eval { 
    my $result = $api_instance->agent_create_reply_draft(email_id => $email_id, reply_to_email_options => $reply_to_email_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_create_reply_draft: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()|  | 
 **reply_to_email_options** | [**ReplyToEmailOptions**](ReplyToEmailOptions)|  | 

### Return type

[**EmailDraftDto**](EmailDraftDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_create_totp_device_for_base32_secret_key**
> TotpDeviceDto agent_create_totp_device_for_base32_secret_key(create_totp_device_base32_secret_key_options => $create_totp_device_base32_secret_key_options)

Create an agent-managed TOTP device from a base32 secret key

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $create_totp_device_base32_secret_key_options = MailSlurp::Object::CreateTotpDeviceBase32SecretKeyOptions->new(); # CreateTotpDeviceBase32SecretKeyOptions | 

eval { 
    my $result = $api_instance->agent_create_totp_device_for_base32_secret_key(create_totp_device_base32_secret_key_options => $create_totp_device_base32_secret_key_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_create_totp_device_for_base32_secret_key: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_totp_device_base32_secret_key_options** | [**CreateTotpDeviceBase32SecretKeyOptions**](CreateTotpDeviceBase32SecretKeyOptions)|  | 

### Return type

[**TotpDeviceDto**](TotpDeviceDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_create_totp_device_for_custom**
> TotpDeviceDto agent_create_totp_device_for_custom(create_totp_device_custom_options => $create_totp_device_custom_options)

Create an agent-managed TOTP device from custom options

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $create_totp_device_custom_options = MailSlurp::Object::CreateTotpDeviceCustomOptions->new(); # CreateTotpDeviceCustomOptions | 

eval { 
    my $result = $api_instance->agent_create_totp_device_for_custom(create_totp_device_custom_options => $create_totp_device_custom_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_create_totp_device_for_custom: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_totp_device_custom_options** | [**CreateTotpDeviceCustomOptions**](CreateTotpDeviceCustomOptions)|  | 

### Return type

[**TotpDeviceDto**](TotpDeviceDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_create_totp_device_for_otp_auth_url**
> TotpDeviceDto agent_create_totp_device_for_otp_auth_url(create_totp_device_otp_auth_url_options => $create_totp_device_otp_auth_url_options)

Create an agent-managed TOTP device from an OTP Auth URL

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $create_totp_device_otp_auth_url_options = MailSlurp::Object::CreateTotpDeviceOtpAuthUrlOptions->new(); # CreateTotpDeviceOtpAuthUrlOptions | 

eval { 
    my $result = $api_instance->agent_create_totp_device_for_otp_auth_url(create_totp_device_otp_auth_url_options => $create_totp_device_otp_auth_url_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_create_totp_device_for_otp_auth_url: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_totp_device_otp_auth_url_options** | [**CreateTotpDeviceOtpAuthUrlOptions**](CreateTotpDeviceOtpAuthUrlOptions)|  | 

### Return type

[**TotpDeviceDto**](TotpDeviceDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_defer_work_item**
> AgentDeferredWorkItemDto agent_defer_work_item(conversation_id => $conversation_id, defer_agent_work_item_options => $defer_agent_work_item_options)

Defer a work item to human review

Creates or returns the active review handoff and releases the supplied claim after the handoff is durable. Deferral is a normal workflow result rather than an operational failure.

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $conversation_id = null; # string | 
my $defer_agent_work_item_options = MailSlurp::Object::DeferAgentWorkItemOptions->new(); # DeferAgentWorkItemOptions | 

eval { 
    my $result = $api_instance->agent_defer_work_item(conversation_id => $conversation_id, defer_agent_work_item_options => $defer_agent_work_item_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_defer_work_item: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **conversation_id** | [**string**]()|  | 
 **defer_agent_work_item_options** | [**DeferAgentWorkItemOptions**](DeferAgentWorkItemOptions)|  | 

### Return type

[**AgentDeferredWorkItemDto**](AgentDeferredWorkItemDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_delete_email_draft**
> agent_delete_email_draft(inbox_id => $inbox_id, draft_id => $draft_id)

Delete a scoped email draft for an agent

Deletes a saved draft without sending it.

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $inbox_id = null; # string | ID of inbox the draft belongs to
my $draft_id = null; # string | ID of draft

eval { 
    $api_instance->agent_delete_email_draft(inbox_id => $inbox_id, draft_id => $draft_id);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_delete_email_draft: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **inbox_id** | [**string**]()| ID of inbox the draft belongs to | 
 **draft_id** | [**string**]()| ID of draft | 

### Return type

void (empty response body)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_delete_totp_device**
> agent_delete_totp_device(id => $id)

Delete an agent-managed TOTP device

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $id = null; # string | 

eval { 
    $api_instance->agent_delete_totp_device(id => $id);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_delete_totp_device: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | [**string**]()|  | 

### Return type

void (empty response body)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_extract_email_attachment_text**
> ExtractAttachmentTextResult agent_extract_email_attachment_text(email_id => $email_id, attachment_id => $attachment_id, extract_attachment_text_options => $extract_attachment_text_options)

Extract text from a scoped email attachment for an agent

Extracts bounded text only after verifying both the email scope and that the attachment belongs to that email. List attachments first instead of guessing IDs.

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | 
my $attachment_id = "attachment_id_example"; # string | 
my $extract_attachment_text_options = MailSlurp::Object::ExtractAttachmentTextOptions->new(); # ExtractAttachmentTextOptions | 

eval { 
    my $result = $api_instance->agent_extract_email_attachment_text(email_id => $email_id, attachment_id => $attachment_id, extract_attachment_text_options => $extract_attachment_text_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_extract_email_attachment_text: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()|  | 
 **attachment_id** | **string**|  | 
 **extract_attachment_text_options** | [**ExtractAttachmentTextOptions**](ExtractAttachmentTextOptions)|  | [optional] 

### Return type

[**ExtractAttachmentTextResult**](ExtractAttachmentTextResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_generate_totp_device_code**
> TotpDeviceCodeDto agent_generate_totp_device_code(id => $id, at => $at, min_seconds_until_expire => $min_seconds_until_expire)

Generate a code for an agent-managed TOTP device

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $id = null; # string | 
my $at = DateTime->from_epoch(epoch => str2time('null')); # DateTime | 
my $min_seconds_until_expire = 5; # int | Minimum remaining code lifetime. The request may wait for the next period when needed.

eval { 
    my $result = $api_instance->agent_generate_totp_device_code(id => $id, at => $at, min_seconds_until_expire => $min_seconds_until_expire);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_generate_totp_device_code: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | [**string**]()|  | 
 **at** | **DateTime**|  | [optional] 
 **min_seconds_until_expire** | **int**| Minimum remaining code lifetime. The request may wait for the next period when needed. | [optional] [default to 5]

### Return type

[**TotpDeviceCodeDto**](TotpDeviceCodeDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_get_capabilities**
> AgentCapabilitiesDto agent_get_capabilities()

Discover this agent connection's capabilities

Returns the connection identity, role, effective permission names, declared resource scope, feature availability, and server-enforced limits. Call this once during worker startup instead of hard-coding role behavior.

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);


eval { 
    my $result = $api_instance->agent_get_capabilities();
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_get_capabilities: $@\n";
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**AgentCapabilitiesDto**](AgentCapabilitiesDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_get_conversation_v2**
> AgentConversationDetailV2Dto agent_get_conversation_v2(conversation_id => $conversation_id)

Get one scoped conversation

Returns the projected conversation plus this connection's bounded activity timeline, internal notes, and active human-review handoff.

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $conversation_id = null; # string | 

eval { 
    my $result = $api_instance->agent_get_conversation_v2(conversation_id => $conversation_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_get_conversation_v2: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **conversation_id** | [**string**]()|  | 

### Return type

[**AgentConversationDetailV2Dto**](AgentConversationDetailV2Dto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_get_email**
> Email agent_get_email(email_id => $email_id)

Get scoped hydrated email for an agent

Returns parsed email content after resolving the message inbox and checking agent scope.

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | ID of email to inspect

eval { 
    my $result = $api_instance->agent_get_email(email_id => $email_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_get_email: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()| ID of email to inspect | 

### Return type

[**Email**](Email)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_get_email_draft**
> EmailDraftDto agent_get_email_draft(inbox_id => $inbox_id, draft_id => $draft_id)

Get a scoped email draft for an agent

Returns a saved draft including the full SendEmailOptions payload.

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $inbox_id = null; # string | ID of inbox the draft belongs to
my $draft_id = null; # string | ID of draft

eval { 
    my $result = $api_instance->agent_get_email_draft(inbox_id => $inbox_id, draft_id => $draft_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_get_email_draft: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **inbox_id** | [**string**]()| ID of inbox the draft belongs to | 
 **draft_id** | [**string**]()| ID of draft | 

### Return type

[**EmailDraftDto**](EmailDraftDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_get_email_summary**
> EmailPreview agent_get_email_summary(email_id => $email_id)

Get scoped email summary for an agent

Returns lightweight metadata and headers for an email after resolving its inbox and checking the agent key scope.

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | ID of email to inspect

eval { 
    my $result = $api_instance->agent_get_email_summary(email_id => $email_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_get_email_summary: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()| ID of email to inspect | 

### Return type

[**EmailPreview**](EmailPreview)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_get_email_thread**
> ScopedEmailThread agent_get_email_thread(email_id => $email_id, sort => $sort)

Get a scoped email thread for an agent

Returns thread metadata and ordered messages using an email ID as the authorization anchor. Arbitrary thread-ID probing is not allowed.

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | 
my $sort = 'ASC'; # string | 

eval { 
    my $result = $api_instance->agent_get_email_thread(email_id => $email_id, sort => $sort);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_get_email_thread: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()|  | 
 **sort** | **string**|  | [optional] [default to &#39;ASC&#39;]

### Return type

[**ScopedEmailThread**](ScopedEmailThread)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_get_latest_inbox_email**
> Email agent_get_latest_inbox_email(inbox_id => $inbox_id, timeout_millis => $timeout_millis, unread_only => $unread_only, since => $since, before => $before)

Get latest scoped inbox email for an agent

Waits for and returns the latest email in one scoped inbox. This is the agent-shaped equivalent of latest-message polling.

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $inbox_id = null; # string | ID of inbox the agent may read
my $timeout_millis = 30000; # int | Timeout milliseconds to wait for latest email
my $unread_only = false; # boolean | Only return unread emails
my $since = DateTime->from_epoch(epoch => str2time('null')); # DateTime | Only return email received at or after this time
my $before = DateTime->from_epoch(epoch => str2time('null')); # DateTime | Only return email received before this time

eval { 
    my $result = $api_instance->agent_get_latest_inbox_email(inbox_id => $inbox_id, timeout_millis => $timeout_millis, unread_only => $unread_only, since => $since, before => $before);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_get_latest_inbox_email: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **inbox_id** | [**string**]()| ID of inbox the agent may read | 
 **timeout_millis** | **int**| Timeout milliseconds to wait for latest email | [optional] [default to 30000]
 **unread_only** | **boolean**| Only return unread emails | [optional] [default to false]
 **since** | **DateTime**| Only return email received at or after this time | [optional] 
 **before** | **DateTime**| Only return email received before this time | [optional] 

### Return type

[**Email**](Email)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_get_next_work_item**
> AgentWorkItemDto agent_get_next_work_item(get_next_agent_work_item_options => $get_next_agent_work_item_options)

Claim the next conversation work item

Selects the oldest available scoped conversation and atomically claims it for one worker. This combines queue selection and claim acquisition so concurrent workers do not need to coordinate those steps themselves.

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $get_next_agent_work_item_options = MailSlurp::Object::GetNextAgentWorkItemOptions->new(); # GetNextAgentWorkItemOptions | 

eval { 
    my $result = $api_instance->agent_get_next_work_item(get_next_agent_work_item_options => $get_next_agent_work_item_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_get_next_work_item: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **get_next_agent_work_item_options** | [**GetNextAgentWorkItemOptions**](GetNextAgentWorkItemOptions)|  | 

### Return type

[**AgentWorkItemDto**](AgentWorkItemDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_get_phone_message_thread_items**
> PagePhoneMessageThreadItemProjection agent_get_phone_message_thread_items(phone_number_id => $phone_number_id, other_phone_number => $other_phone_number, page => $page, size => $size)

List SMS thread messages

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $phone_number_id = null; # string | 
my $other_phone_number = "other_phone_number_example"; # string | Other participant phone number in E.164 format
my $page = 0; # int | 
my $size = 20; # int | 

eval { 
    my $result = $api_instance->agent_get_phone_message_thread_items(phone_number_id => $phone_number_id, other_phone_number => $other_phone_number, page => $page, size => $size);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_get_phone_message_thread_items: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **phone_number_id** | [**string**]()|  | 
 **other_phone_number** | **string**| Other participant phone number in E.164 format | 
 **page** | **int**|  | [optional] [default to 0]
 **size** | **int**|  | [optional] [default to 20]

### Return type

[**PagePhoneMessageThreadItemProjection**](PagePhoneMessageThreadItemProjection)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_get_phone_message_threads**
> PagePhoneMessageThreadProjection agent_get_phone_message_threads(phone_number_id => $phone_number_id, page => $page, size => $size)

List SMS threads

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $phone_number_id = null; # string | 
my $page = 0; # int | 
my $size = 20; # int | 

eval { 
    my $result = $api_instance->agent_get_phone_message_threads(phone_number_id => $phone_number_id, page => $page, size => $size);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_get_phone_message_threads: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **phone_number_id** | [**string**]()|  | 
 **page** | **int**|  | [optional] [default to 0]
 **size** | **int**|  | [optional] [default to 20]

### Return type

[**PagePhoneMessageThreadProjection**](PagePhoneMessageThreadProjection)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_get_phone_number**
> PhoneNumberDto agent_get_phone_number(phone_number_id => $phone_number_id)

Get an assigned phone number

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $phone_number_id = null; # string | 

eval { 
    my $result = $api_instance->agent_get_phone_number(phone_number_id => $phone_number_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_get_phone_number: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **phone_number_id** | [**string**]()|  | 

### Return type

[**PhoneNumberDto**](PhoneNumberDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_get_phone_numbers**
> PageAgentPhoneNumber agent_get_phone_numbers(page => $page, size => $size, sort => $sort, search => $search)

List assigned phone numbers

Returns only active phone numbers explicitly assigned to this agent connection.

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $page = 0; # int | 
my $size = 20; # int | 
my $sort = 'DESC'; # string | 
my $search = "search_example"; # string | 

eval { 
    my $result = $api_instance->agent_get_phone_numbers(page => $page, size => $size, sort => $sort, search => $search);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_get_phone_numbers: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**|  | [optional] [default to 0]
 **size** | **int**|  | [optional] [default to 20]
 **sort** | **string**|  | [optional] [default to &#39;DESC&#39;]
 **search** | **string**|  | [optional] 

### Return type

[**PageAgentPhoneNumber**](PageAgentPhoneNumber)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_get_received_sms_message**
> SmsDto agent_get_received_sms_message(phone_number_id => $phone_number_id, sms_id => $sms_id)

Get received SMS

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $phone_number_id = null; # string | 
my $sms_id = null; # string | 

eval { 
    my $result = $api_instance->agent_get_received_sms_message(phone_number_id => $phone_number_id, sms_id => $sms_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_get_received_sms_message: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **phone_number_id** | [**string**]()|  | 
 **sms_id** | [**string**]()|  | 

### Return type

[**SmsDto**](SmsDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_get_received_sms_messages**
> PageSmsProjection agent_get_received_sms_messages(phone_number_id => $phone_number_id, page => $page, size => $size, sort => $sort, since => $since, before => $before, search => $search, favourite => $favourite)

List received SMS for an assigned phone number

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $phone_number_id = null; # string | 
my $page = 0; # int | 
my $size = 20; # int | 
my $sort = 'DESC'; # string | 
my $since = DateTime->from_epoch(epoch => str2time('null')); # DateTime | 
my $before = DateTime->from_epoch(epoch => str2time('null')); # DateTime | 
my $search = "search_example"; # string | 
my $favourite = null; # boolean | 

eval { 
    my $result = $api_instance->agent_get_received_sms_messages(phone_number_id => $phone_number_id, page => $page, size => $size, sort => $sort, since => $since, before => $before, search => $search, favourite => $favourite);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_get_received_sms_messages: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **phone_number_id** | [**string**]()|  | 
 **page** | **int**|  | [optional] [default to 0]
 **size** | **int**|  | [optional] [default to 20]
 **sort** | **string**|  | [optional] [default to &#39;DESC&#39;]
 **since** | **DateTime**|  | [optional] 
 **before** | **DateTime**|  | [optional] 
 **search** | **string**|  | [optional] 
 **favourite** | **boolean**|  | [optional] 

### Return type

[**PageSmsProjection**](PageSmsProjection)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_get_sent_sms_message**
> SentSmsDto agent_get_sent_sms_message(phone_number_id => $phone_number_id, sent_sms_id => $sent_sms_id)

Get sent SMS

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $phone_number_id = null; # string | 
my $sent_sms_id = null; # string | 

eval { 
    my $result = $api_instance->agent_get_sent_sms_message(phone_number_id => $phone_number_id, sent_sms_id => $sent_sms_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_get_sent_sms_message: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **phone_number_id** | [**string**]()|  | 
 **sent_sms_id** | [**string**]()|  | 

### Return type

[**SentSmsDto**](SentSmsDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_get_sent_sms_messages**
> PageSentSmsProjection agent_get_sent_sms_messages(phone_number_id => $phone_number_id, page => $page, size => $size, sort => $sort, since => $since, before => $before, search => $search)

List sent SMS for an assigned phone number

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $phone_number_id = null; # string | 
my $page = 0; # int | 
my $size = 20; # int | 
my $sort = 'DESC'; # string | 
my $since = DateTime->from_epoch(epoch => str2time('null')); # DateTime | 
my $before = DateTime->from_epoch(epoch => str2time('null')); # DateTime | 
my $search = "search_example"; # string | 

eval { 
    my $result = $api_instance->agent_get_sent_sms_messages(phone_number_id => $phone_number_id, page => $page, size => $size, sort => $sort, since => $since, before => $before, search => $search);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_get_sent_sms_messages: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **phone_number_id** | [**string**]()|  | 
 **page** | **int**|  | [optional] [default to 0]
 **size** | **int**|  | [optional] [default to 20]
 **sort** | **string**|  | [optional] [default to &#39;DESC&#39;]
 **since** | **DateTime**|  | [optional] 
 **before** | **DateTime**|  | [optional] 
 **search** | **string**|  | [optional] 

### Return type

[**PageSentSmsProjection**](PageSentSmsProjection)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_get_sms_conversation**
> AgentSmsConversationDetailDto agent_get_sms_conversation(conversation_id => $conversation_id)

Get one SMS conversation

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $conversation_id = null; # string | 

eval { 
    my $result = $api_instance->agent_get_sms_conversation(conversation_id => $conversation_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_get_sms_conversation: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **conversation_id** | [**string**]()|  | 

### Return type

[**AgentSmsConversationDetailDto**](AgentSmsConversationDetailDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_get_totp_device**
> TotpDeviceDto agent_get_totp_device(id => $id)

Get an agent-accessible TOTP device

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $id = null; # string | 

eval { 
    my $result = $api_instance->agent_get_totp_device(id => $id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_get_totp_device: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | [**string**]()|  | 

### Return type

[**TotpDeviceDto**](TotpDeviceDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_get_totp_device_by**
> TotpDeviceOptionalDto agent_get_totp_device_by(name => $name, issuer => $issuer, username => $username)

Find an agent-accessible TOTP device by name, issuer, or username

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $name = "name_example"; # string | 
my $issuer = "issuer_example"; # string | 
my $username = "username_example"; # string | 

eval { 
    my $result = $api_instance->agent_get_totp_device_by(name => $name, issuer => $issuer, username => $username);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_get_totp_device_by: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **string**|  | [optional] 
 **issuer** | **string**|  | [optional] 
 **username** | **string**|  | [optional] 

### Return type

[**TotpDeviceOptionalDto**](TotpDeviceOptionalDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_get_totp_devices**
> PageTotpDeviceProjection agent_get_totp_devices(page => $page, size => $size, sort => $sort, issuer => $issuer, username => $username)

List agent-accessible TOTP devices

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $page = 0; # int | 
my $size = 20; # int | 
my $sort = 'DESC'; # string | 
my $issuer = "issuer_example"; # string | 
my $username = "username_example"; # string | 

eval { 
    my $result = $api_instance->agent_get_totp_devices(page => $page, size => $size, sort => $sort, issuer => $issuer, username => $username);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_get_totp_devices: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**|  | [optional] [default to 0]
 **size** | **int**|  | [optional] [default to 20]
 **sort** | **string**|  | [optional] [default to &#39;DESC&#39;]
 **issuer** | **string**|  | [optional] 
 **username** | **string**|  | [optional] 

### Return type

[**PageTotpDeviceProjection**](PageTotpDeviceProjection)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_list_accessible_inboxes**
> AccessibleInboxList agent_list_accessible_inboxes(size => $size, sort => $sort)

List inboxes accessible to an agent

Returns the inbox IDs, addresses, names, and tags visible to this resource-scoped agent key. Agents should use this endpoint instead of guessing inbox IDs.

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $size = 20; # int | 
my $sort = 'ASC'; # string | 

eval { 
    my $result = $api_instance->agent_list_accessible_inboxes(size => $size, sort => $sort);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_list_accessible_inboxes: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **size** | **int**|  | [optional] [default to 20]
 **sort** | **string**|  | [optional] [default to &#39;ASC&#39;]

### Return type

[**AccessibleInboxList**](AccessibleInboxList)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_list_automation_events**
> AgentAutomationEventPageDto agent_list_automation_events(cursor => $cursor, event_type => $event_type, size => $size, wait_seconds => $wait_seconds)

Read durable scoped automation events

Returns an ordered at-least-once event batch. Persist nextCursor after processing and deduplicate by eventId. waitSeconds enables bounded long polling; production workers should not continuously call latest-email polling.

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $cursor = "cursor_example"; # string | 
my $event_type = [("null")]; # ARRAY[string] | 
my $size = 20; # int | 
my $wait_seconds = 0; # int | 

eval { 
    my $result = $api_instance->agent_list_automation_events(cursor => $cursor, event_type => $event_type, size => $size, wait_seconds => $wait_seconds);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_list_automation_events: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **cursor** | **string**|  | [optional] 
 **event_type** | [**ARRAY[string]**](string)|  | [optional] 
 **size** | **int**|  | [optional] [default to 20]
 **wait_seconds** | **int**|  | [optional] [default to 0]

### Return type

[**AgentAutomationEventPageDto**](AgentAutomationEventPageDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_list_conversations_v2**
> AgentConversationCursorPageDto agent_list_conversations_v2(workflow_state => $workflow_state, outcome => $outcome, review_status => $review_status, inbox_id => $inbox_id, unread => $unread, has_attachments => $has_attachments, since => $since, before => $before, search => $search, sort => $sort, cursor => $cursor, size => $size)

List active conversations with an opaque keyset cursor

Reads the bounded mail-thread projection and applies current connection scope on every request. Persist nextCursor only after processing the returned page. Exact totals are intentionally omitted.

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $workflow_state = "workflow_state_example"; # string | 
my $outcome = "outcome_example"; # string | 
my $review_status = "review_status_example"; # string | 
my $inbox_id = null; # string | 
my $unread = null; # boolean | 
my $has_attachments = null; # boolean | 
my $since = DateTime->from_epoch(epoch => str2time('null')); # DateTime | 
my $before = DateTime->from_epoch(epoch => str2time('null')); # DateTime | 
my $search = "search_example"; # string | 
my $sort = 'LAST_MESSAGE_DESC'; # string | 
my $cursor = "cursor_example"; # string | 
my $size = 20; # int | 

eval { 
    my $result = $api_instance->agent_list_conversations_v2(workflow_state => $workflow_state, outcome => $outcome, review_status => $review_status, inbox_id => $inbox_id, unread => $unread, has_attachments => $has_attachments, since => $since, before => $before, search => $search, sort => $sort, cursor => $cursor, size => $size);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_list_conversations_v2: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workflow_state** | **string**|  | [optional] 
 **outcome** | **string**|  | [optional] 
 **review_status** | **string**|  | [optional] 
 **inbox_id** | [**string**]()|  | [optional] 
 **unread** | **boolean**|  | [optional] 
 **has_attachments** | **boolean**|  | [optional] 
 **since** | **DateTime**|  | [optional] 
 **before** | **DateTime**|  | [optional] 
 **search** | **string**|  | [optional] 
 **sort** | **string**|  | [optional] [default to &#39;LAST_MESSAGE_DESC&#39;]
 **cursor** | **string**|  | [optional] 
 **size** | **int**|  | [optional] [default to 20]

### Return type

[**AgentConversationCursorPageDto**](AgentConversationCursorPageDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_list_email_attachments**
> ARRAY[AttachmentMetaData] agent_list_email_attachments(email_id => $email_id)

List attachments on a scoped email for an agent

Returns bounded attachment metadata only after verifying the email belongs to an inbox visible to the agent key.

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | 

eval { 
    my $result = $api_instance->agent_list_email_attachments(email_id => $email_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_list_email_attachments: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()|  | 

### Return type

[**ARRAY[AttachmentMetaData]**](AttachmentMetaData)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_list_email_drafts**
> PageEmailDraftProjection agent_list_email_drafts(inbox_id => $inbox_id, page => $page, size => $size, sort => $sort)

List scoped email drafts for an agent

Lists draft previews for one scoped inbox.

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $inbox_id = null; # string | ID of inbox to list drafts for
my $page = 0; # int | Optional page index in draft pagination
my $size = 20; # int | Optional page size in draft pagination
my $sort = 'ASC'; # string | Optional createdAt sort direction ASC or DESC

eval { 
    my $result = $api_instance->agent_list_email_drafts(inbox_id => $inbox_id, page => $page, size => $size, sort => $sort);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_list_email_drafts: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **inbox_id** | [**string**]()| ID of inbox to list drafts for | 
 **page** | **int**| Optional page index in draft pagination | [optional] [default to 0]
 **size** | **int**| Optional page size in draft pagination | [optional] [default to 20]
 **sort** | **string**| Optional createdAt sort direction ASC or DESC | [optional] [default to &#39;ASC&#39;]

### Return type

[**PageEmailDraftProjection**](PageEmailDraftProjection)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_list_inbox_emails**
> PageEmailPreview agent_list_inbox_emails(inbox_id => $inbox_id, page => $page, size => $size, sort => $sort, since => $since, before => $before, sync_connectors => $sync_connectors)

List scoped inbox emails for an agent

Returns paginated email previews for one inbox after checking the agent key has AGENT_READ_EMAIL and is scoped to the inbox.

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $inbox_id = null; # string | ID of inbox the agent may read
my $page = 0; # int | Optional page index in inbox emails list pagination
my $size = 20; # int | Optional page size in inbox emails list pagination
my $sort = 'ASC'; # string | Optional createdAt sort direction ASC or DESC
my $since = DateTime->from_epoch(epoch => str2time('null')); # DateTime | Optional filter by received after given date time
my $before = DateTime->from_epoch(epoch => str2time('null')); # DateTime | Optional filter by received before given date time
my $sync_connectors = null; # boolean | Sync connectors before fetching emails

eval { 
    my $result = $api_instance->agent_list_inbox_emails(inbox_id => $inbox_id, page => $page, size => $size, sort => $sort, since => $since, before => $before, sync_connectors => $sync_connectors);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_list_inbox_emails: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **inbox_id** | [**string**]()| ID of inbox the agent may read | 
 **page** | **int**| Optional page index in inbox emails list pagination | [optional] [default to 0]
 **size** | **int**| Optional page size in inbox emails list pagination | [optional] [default to 20]
 **sort** | **string**| Optional createdAt sort direction ASC or DESC | [optional] [default to &#39;ASC&#39;]
 **since** | **DateTime**| Optional filter by received after given date time | [optional] 
 **before** | **DateTime**| Optional filter by received before given date time | [optional] 
 **sync_connectors** | **boolean**| Sync connectors before fetching emails | [optional] 

### Return type

[**PageEmailPreview**](PageEmailPreview)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_list_inbox_threads**
> PageEmailThreadProjection agent_list_inbox_threads(inbox_id => $inbox_id, page => $page, size => $size, sort => $sort, search => $search, since => $since, before => $before)

List scoped inbox threads for an agent

Lists conversation threads for one scoped inbox, including unread state, attachment presence, message count, and latest-message excerpts.

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $inbox_id = null; # string | 
my $page = 0; # int | 
my $size = 20; # int | 
my $sort = 'DESC'; # string | 
my $search = "search_example"; # string | 
my $since = DateTime->from_epoch(epoch => str2time('null')); # DateTime | 
my $before = DateTime->from_epoch(epoch => str2time('null')); # DateTime | 

eval { 
    my $result = $api_instance->agent_list_inbox_threads(inbox_id => $inbox_id, page => $page, size => $size, sort => $sort, search => $search, since => $since, before => $before);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_list_inbox_threads: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **inbox_id** | [**string**]()|  | 
 **page** | **int**|  | [optional] [default to 0]
 **size** | **int**|  | [optional] [default to 20]
 **sort** | **string**|  | [optional] [default to &#39;DESC&#39;]
 **search** | **string**|  | [optional] 
 **since** | **DateTime**|  | [optional] 
 **before** | **DateTime**|  | [optional] 

### Return type

[**PageEmailThreadProjection**](PageEmailThreadProjection)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_list_sms_conversations**
> AgentSmsConversationCursorPageDto agent_list_sms_conversations(workflow_state => $workflow_state, outcome => $outcome, review_status => $review_status, phone_number_id => $phone_number_id, unread => $unread, has_media => $has_media, since => $since, before => $before, search => $search, sort => $sort, cursor => $cursor, size => $size)

List active SMS conversations

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $workflow_state = "workflow_state_example"; # string | 
my $outcome = "outcome_example"; # string | 
my $review_status = "review_status_example"; # string | 
my $phone_number_id = null; # string | 
my $unread = null; # boolean | 
my $has_media = null; # boolean | 
my $since = DateTime->from_epoch(epoch => str2time('null')); # DateTime | 
my $before = DateTime->from_epoch(epoch => str2time('null')); # DateTime | 
my $search = "search_example"; # string | 
my $sort = 'LAST_MESSAGE_DESC'; # string | 
my $cursor = "cursor_example"; # string | 
my $size = 20; # int | 

eval { 
    my $result = $api_instance->agent_list_sms_conversations(workflow_state => $workflow_state, outcome => $outcome, review_status => $review_status, phone_number_id => $phone_number_id, unread => $unread, has_media => $has_media, since => $since, before => $before, search => $search, sort => $sort, cursor => $cursor, size => $size);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_list_sms_conversations: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **workflow_state** | **string**|  | [optional] 
 **outcome** | **string**|  | [optional] 
 **review_status** | **string**|  | [optional] 
 **phone_number_id** | [**string**]()|  | [optional] 
 **unread** | **boolean**|  | [optional] 
 **has_media** | **boolean**|  | [optional] 
 **since** | **DateTime**|  | [optional] 
 **before** | **DateTime**|  | [optional] 
 **search** | **string**|  | [optional] 
 **sort** | **string**|  | [optional] [default to &#39;LAST_MESSAGE_DESC&#39;]
 **cursor** | **string**|  | [optional] 
 **size** | **int**|  | [optional] [default to 20]

### Return type

[**AgentSmsConversationCursorPageDto**](AgentSmsConversationCursorPageDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_prepare_work_item_reply**
> AgentPreparedReplyDto agent_prepare_work_item_reply(conversation_id => $conversation_id, prepare_agent_reply_options => $prepare_agent_reply_options)

Prepare a guarded reply draft

Checks that the selected conversation and latest inbound email are still current, then creates a correctly threaded reply draft. An optional internal note records context for human review without sending email.

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $conversation_id = null; # string | 
my $prepare_agent_reply_options = MailSlurp::Object::PrepareAgentReplyOptions->new(); # PrepareAgentReplyOptions | 

eval { 
    my $result = $api_instance->agent_prepare_work_item_reply(conversation_id => $conversation_id, prepare_agent_reply_options => $prepare_agent_reply_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_prepare_work_item_reply: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **conversation_id** | [**string**]()|  | 
 **prepare_agent_reply_options** | [**PrepareAgentReplyOptions**](PrepareAgentReplyOptions)|  | 

### Return type

[**AgentPreparedReplyDto**](AgentPreparedReplyDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_release_conversation_claim**
> agent_release_conversation_claim(conversation_id => $conversation_id, claim_id => $claim_id)

Release a conversation claim

Release is idempotent; repeating it does not fail.

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $conversation_id = null; # string | 
my $claim_id = null; # string | 

eval { 
    $api_instance->agent_release_conversation_claim(conversation_id => $conversation_id, claim_id => $claim_id);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_release_conversation_claim: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **conversation_id** | [**string**]()|  | 
 **claim_id** | [**string**]()|  | 

### Return type

void (empty response body)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_release_sms_claim**
> agent_release_sms_claim(conversation_id => $conversation_id, claim_id => $claim_id)

Release an SMS conversation claim

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $conversation_id = null; # string | 
my $claim_id = null; # string | 

eval { 
    $api_instance->agent_release_sms_claim(conversation_id => $conversation_id, claim_id => $claim_id);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_release_sms_claim: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **conversation_id** | [**string**]()|  | 
 **claim_id** | [**string**]()|  | 

### Return type

void (empty response body)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_renew_conversation_claim**
> AgentConversationClaimDto agent_renew_conversation_claim(conversation_id => $conversation_id, claim_id => $claim_id, renew_agent_conversation_claim_options => $renew_agent_conversation_claim_options)

Renew a conversation claim

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $conversation_id = null; # string | 
my $claim_id = null; # string | 
my $renew_agent_conversation_claim_options = MailSlurp::Object::RenewAgentConversationClaimOptions->new(); # RenewAgentConversationClaimOptions | 

eval { 
    my $result = $api_instance->agent_renew_conversation_claim(conversation_id => $conversation_id, claim_id => $claim_id, renew_agent_conversation_claim_options => $renew_agent_conversation_claim_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_renew_conversation_claim: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **conversation_id** | [**string**]()|  | 
 **claim_id** | [**string**]()|  | 
 **renew_agent_conversation_claim_options** | [**RenewAgentConversationClaimOptions**](RenewAgentConversationClaimOptions)|  | 

### Return type

[**AgentConversationClaimDto**](AgentConversationClaimDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_renew_sms_claim**
> AgentConversationClaimDto agent_renew_sms_claim(conversation_id => $conversation_id, claim_id => $claim_id, renew_agent_conversation_claim_options => $renew_agent_conversation_claim_options)

Renew an SMS conversation claim

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $conversation_id = null; # string | 
my $claim_id = null; # string | 
my $renew_agent_conversation_claim_options = MailSlurp::Object::RenewAgentConversationClaimOptions->new(); # RenewAgentConversationClaimOptions | 

eval { 
    my $result = $api_instance->agent_renew_sms_claim(conversation_id => $conversation_id, claim_id => $claim_id, renew_agent_conversation_claim_options => $renew_agent_conversation_claim_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_renew_sms_claim: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **conversation_id** | [**string**]()|  | 
 **claim_id** | [**string**]()|  | 
 **renew_agent_conversation_claim_options** | [**RenewAgentConversationClaimOptions**](RenewAgentConversationClaimOptions)|  | 

### Return type

[**AgentConversationClaimDto**](AgentConversationClaimDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_reply_to_email**
> SentEmailDto agent_reply_to_email(email_id => $email_id, reply_to_email_options => $reply_to_email_options, idempotency_key => $idempotency_key, expected_conversation_version => $expected_conversation_version, expected_latest_email_id => $expected_latest_email_id)

Reply to a scoped email as an agent

Sends a reply using the original conversation context after checking AGENT_REPLY_EMAIL and inbox scope.

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | ID of email to reply to
my $reply_to_email_options = MailSlurp::Object::ReplyToEmailOptions->new(); # ReplyToEmailOptions | 
my $idempotency_key = "idempotency_key_example"; # string | 
my $expected_conversation_version = 789; # int | 
my $expected_latest_email_id = null; # string | 

eval { 
    my $result = $api_instance->agent_reply_to_email(email_id => $email_id, reply_to_email_options => $reply_to_email_options, idempotency_key => $idempotency_key, expected_conversation_version => $expected_conversation_version, expected_latest_email_id => $expected_latest_email_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_reply_to_email: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()| ID of email to reply to | 
 **reply_to_email_options** | [**ReplyToEmailOptions**](ReplyToEmailOptions)|  | 
 **idempotency_key** | **string**|  | [optional] 
 **expected_conversation_version** | **int**|  | [optional] 
 **expected_latest_email_id** | [**string**]()|  | [optional] 

### Return type

[**SentEmailDto**](SentEmailDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_reply_to_sms**
> SentSmsDto agent_reply_to_sms(phone_number_id => $phone_number_id, sms_id => $sms_id, sms_reply_options => $sms_reply_options, idempotency_key => $idempotency_key, expected_conversation_version => $expected_conversation_version, expected_latest_message_id => $expected_latest_message_id)

Reply to received SMS

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $phone_number_id = null; # string | 
my $sms_id = null; # string | 
my $sms_reply_options = MailSlurp::Object::SmsReplyOptions->new(); # SmsReplyOptions | 
my $idempotency_key = "idempotency_key_example"; # string | 
my $expected_conversation_version = 789; # int | 
my $expected_latest_message_id = null; # string | 

eval { 
    my $result = $api_instance->agent_reply_to_sms(phone_number_id => $phone_number_id, sms_id => $sms_id, sms_reply_options => $sms_reply_options, idempotency_key => $idempotency_key, expected_conversation_version => $expected_conversation_version, expected_latest_message_id => $expected_latest_message_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_reply_to_sms: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **phone_number_id** | [**string**]()|  | 
 **sms_id** | [**string**]()|  | 
 **sms_reply_options** | [**SmsReplyOptions**](SmsReplyOptions)|  | 
 **idempotency_key** | **string**|  | [optional] 
 **expected_conversation_version** | **int**|  | [optional] 
 **expected_latest_message_id** | [**string**]()|  | [optional] 

### Return type

[**SentSmsDto**](SentSmsDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_report_worker_heartbeat**
> AgentWorkerHeartbeatDto agent_report_worker_heartbeat(agent_worker_heartbeat_options => $agent_worker_heartbeat_options)

Report a worker heartbeat

Records one running worker instance and its deployed release for owner-side health monitoring. Send this during startup and periodically while the process can accept work; it does not claim or mutate a conversation.

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $agent_worker_heartbeat_options = MailSlurp::Object::AgentWorkerHeartbeatOptions->new(); # AgentWorkerHeartbeatOptions | 

eval { 
    my $result = $api_instance->agent_report_worker_heartbeat(agent_worker_heartbeat_options => $agent_worker_heartbeat_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_report_worker_heartbeat: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **agent_worker_heartbeat_options** | [**AgentWorkerHeartbeatOptions**](AgentWorkerHeartbeatOptions)|  | 

### Return type

[**AgentWorkerHeartbeatDto**](AgentWorkerHeartbeatDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_request_conversation_handoff**
> AgentConversationHandoffDto agent_request_conversation_handoff(conversation_id => $conversation_id, create_agent_conversation_handoff_options => $create_agent_conversation_handoff_options)

Request human review for a conversation

Creates or returns the active handoff and moves the shared workflow state into REVIEW without classifying the request as an operational failure.

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $conversation_id = null; # string | 
my $create_agent_conversation_handoff_options = MailSlurp::Object::CreateAgentConversationHandoffOptions->new(); # CreateAgentConversationHandoffOptions | 

eval { 
    my $result = $api_instance->agent_request_conversation_handoff(conversation_id => $conversation_id, create_agent_conversation_handoff_options => $create_agent_conversation_handoff_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_request_conversation_handoff: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **conversation_id** | [**string**]()|  | 
 **create_agent_conversation_handoff_options** | [**CreateAgentConversationHandoffOptions**](CreateAgentConversationHandoffOptions)|  | 

### Return type

[**AgentConversationHandoffDto**](AgentConversationHandoffDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_request_sms_handoff**
> AgentConversationHandoffDto agent_request_sms_handoff(conversation_id => $conversation_id, create_agent_sms_conversation_handoff_options => $create_agent_sms_conversation_handoff_options)

Request human review for an SMS conversation

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $conversation_id = null; # string | 
my $create_agent_sms_conversation_handoff_options = MailSlurp::Object::CreateAgentSmsConversationHandoffOptions->new(); # CreateAgentSmsConversationHandoffOptions | 

eval { 
    my $result = $api_instance->agent_request_sms_handoff(conversation_id => $conversation_id, create_agent_sms_conversation_handoff_options => $create_agent_sms_conversation_handoff_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_request_sms_handoff: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **conversation_id** | [**string**]()|  | 
 **create_agent_sms_conversation_handoff_options** | [**CreateAgentSmsConversationHandoffOptions**](CreateAgentSmsConversationHandoffOptions)|  | 

### Return type

[**AgentConversationHandoffDto**](AgentConversationHandoffDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_search_inbox_emails**
> ARRAY[EmailPreview] agent_search_inbox_emails(inbox_id => $inbox_id, match_options => $match_options, size => $size, sort => $sort, since => $since, before => $before, unread_only => $unread_only)

Search scoped inbox emails for an agent

Searches one scoped inbox using explicit field matches and attachment conditions. Use this for deterministic automation recovery instead of repeatedly fetching the latest message.

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $inbox_id = null; # string | 
my $match_options = MailSlurp::Object::MatchOptions->new(); # MatchOptions | 
my $size = 20; # int | 
my $sort = 'DESC'; # string | 
my $since = DateTime->from_epoch(epoch => str2time('null')); # DateTime | 
my $before = DateTime->from_epoch(epoch => str2time('null')); # DateTime | 
my $unread_only = null; # boolean | 

eval { 
    my $result = $api_instance->agent_search_inbox_emails(inbox_id => $inbox_id, match_options => $match_options, size => $size, sort => $sort, since => $since, before => $before, unread_only => $unread_only);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_search_inbox_emails: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **inbox_id** | [**string**]()|  | 
 **match_options** | [**MatchOptions**](MatchOptions)|  | 
 **size** | **int**|  | [optional] [default to 20]
 **sort** | **string**|  | [optional] [default to &#39;DESC&#39;]
 **since** | **DateTime**|  | [optional] 
 **before** | **DateTime**|  | [optional] 
 **unread_only** | **boolean**|  | [optional] 

### Return type

[**ARRAY[EmailPreview]**](EmailPreview)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_send_email_draft**
> SentEmailDto agent_send_email_draft(inbox_id => $inbox_id, draft_id => $draft_id, idempotency_key => $idempotency_key)

Send a scoped email draft for an agent

Sends a saved draft through the existing inbox send pipeline and deletes it only after send success.

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $inbox_id = null; # string | ID of inbox the draft belongs to
my $draft_id = null; # string | ID of draft
my $idempotency_key = "idempotency_key_example"; # string | 

eval { 
    my $result = $api_instance->agent_send_email_draft(inbox_id => $inbox_id, draft_id => $draft_id, idempotency_key => $idempotency_key);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_send_email_draft: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **inbox_id** | [**string**]()| ID of inbox the draft belongs to | 
 **draft_id** | [**string**]()| ID of draft | 
 **idempotency_key** | **string**|  | [optional] 

### Return type

[**SentEmailDto**](SentEmailDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_send_sms**
> SentSmsDto agent_send_sms(phone_number_id => $phone_number_id, sms_send_options => $sms_send_options, idempotency_key => $idempotency_key, expected_conversation_version => $expected_conversation_version, expected_latest_message_id => $expected_latest_message_id)

Send SMS from an assigned phone number

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $phone_number_id = null; # string | 
my $sms_send_options = MailSlurp::Object::SmsSendOptions->new(); # SmsSendOptions | 
my $idempotency_key = "idempotency_key_example"; # string | 
my $expected_conversation_version = 789; # int | 
my $expected_latest_message_id = null; # string | 

eval { 
    my $result = $api_instance->agent_send_sms(phone_number_id => $phone_number_id, sms_send_options => $sms_send_options, idempotency_key => $idempotency_key, expected_conversation_version => $expected_conversation_version, expected_latest_message_id => $expected_latest_message_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_send_sms: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **phone_number_id** | [**string**]()|  | 
 **sms_send_options** | [**SmsSendOptions**](SmsSendOptions)|  | 
 **idempotency_key** | **string**|  | [optional] 
 **expected_conversation_version** | **int**|  | [optional] 
 **expected_latest_message_id** | [**string**]()|  | [optional] 

### Return type

[**SentSmsDto**](SentSmsDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_update_email_draft**
> EmailDraftDto agent_update_email_draft(inbox_id => $inbox_id, draft_id => $draft_id, send_email_options => $send_email_options)

Update a scoped email draft for an agent

Replaces the SendEmailOptions stored for a draft. The draft remains attached to its original inbox.

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $inbox_id = null; # string | ID of inbox the draft belongs to
my $draft_id = null; # string | ID of draft
my $send_email_options = MailSlurp::Object::SendEmailOptions->new(); # SendEmailOptions | 

eval { 
    my $result = $api_instance->agent_update_email_draft(inbox_id => $inbox_id, draft_id => $draft_id, send_email_options => $send_email_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_update_email_draft: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **inbox_id** | [**string**]()| ID of inbox the draft belongs to | 
 **draft_id** | [**string**]()| ID of draft | 
 **send_email_options** | [**SendEmailOptions**](SendEmailOptions)|  | 

### Return type

[**EmailDraftDto**](EmailDraftDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_update_inbox**
> InboxDto agent_update_inbox(inbox_id => $inbox_id, update_inbox_options => $update_inbox_options)

Update an inbox visible to an inbox-manager connection

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $inbox_id = null; # string | 
my $update_inbox_options = MailSlurp::Object::UpdateInboxOptions->new(); # UpdateInboxOptions | 

eval { 
    my $result = $api_instance->agent_update_inbox(inbox_id => $inbox_id, update_inbox_options => $update_inbox_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_update_inbox: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **inbox_id** | [**string**]()|  | 
 **update_inbox_options** | [**UpdateInboxOptions**](UpdateInboxOptions)|  | 

### Return type

[**InboxDto**](InboxDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **agent_update_totp_device**
> TotpDeviceDto agent_update_totp_device(id => $id, update_totp_device_options => $update_totp_device_options)

Update an agent-managed TOTP device

### Example 
```perl
use Data::Dumper;
use MailSlurp::AgentControllerApi;
my $api_instance = MailSlurp::AgentControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $id = null; # string | 
my $update_totp_device_options = MailSlurp::Object::UpdateTotpDeviceOptions->new(); # UpdateTotpDeviceOptions | 

eval { 
    my $result = $api_instance->agent_update_totp_device(id => $id, update_totp_device_options => $update_totp_device_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AgentControllerApi->agent_update_totp_device: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | [**string**]()|  | 
 **update_totp_device_options** | [**UpdateTotpDeviceOptions**](UpdateTotpDeviceOptions)|  | 

### Return type

[**TotpDeviceDto**](TotpDeviceDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)


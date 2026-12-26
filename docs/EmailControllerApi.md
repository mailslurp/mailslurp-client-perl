# MailSlurp::EmailControllerApi

## Load the API package
```perl
use MailSlurp::Object::EmailControllerApi;
```

All URIs are relative to *https://api.mailslurp.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**apply_imap_flag_operation**](EmailControllerApi#apply_imap_flag_operation) | **POST** /emails/{emailId}/imap-flag-operation | Set IMAP flags associated with a message. Only supports &#39;\\Seen&#39; flag.
[**can_send**](EmailControllerApi#can_send) | **POST** /emails/can-send | Check whether an email send would be accepted
[**check_email_audit1**](EmailControllerApi#check_email_audit1) | **POST** /emails/{emailId}/check-email-audit | Run aggregate email audit for a stored email
[**check_email_body**](EmailControllerApi#check_email_body) | **POST** /emails/{emailId}/check-email-body | Check email body for broken links, images, and spelling issues
[**check_email_body_feature_support**](EmailControllerApi#check_email_body_feature_support) | **POST** /emails/{emailId}/check-email-body-feature-support | Check client support for features used in a stored email body
[**check_email_client_support**](EmailControllerApi#check_email_client_support) | **POST** /emails/check-email-client-support | Check email-client support for a provided HTML body
[**create_email_audit_for_email**](EmailControllerApi#create_email_audit_for_email) | **POST** /emails/{emailId}/audit | Persist aggregate email audit for a stored email
[**create_email_draft**](EmailControllerApi#create_email_draft) | **POST** /emails/drafts | Create an email draft
[**delete_all_emails**](EmailControllerApi#delete_all_emails) | **DELETE** /emails | Delete all emails in all inboxes.
[**delete_email**](EmailControllerApi#delete_email) | **DELETE** /emails/{emailId} | Delete an email
[**delete_email_draft**](EmailControllerApi#delete_email_draft) | **DELETE** /emails/drafts/{draftId} | Delete an email draft
[**download_attachment**](EmailControllerApi#download_attachment) | **GET** /emails/{emailId}/attachments/{attachmentId} | Get email attachment bytes. Returned as &#x60;octet-stream&#x60; with content type header. If you have trouble with byte responses try the &#x60;downloadAttachmentBase64&#x60; response endpoints and convert the base 64 encoded content to a file or string.
[**download_attachment_base64**](EmailControllerApi#download_attachment_base64) | **GET** /emails/{emailId}/attachments/{attachmentId}/base64 | Get email attachment as base64 encoded string as an alternative to binary responses. Decode the &#x60;base64FileContents&#x60; as a &#x60;utf-8&#x60; encoded string or array of bytes depending on the &#x60;contentType&#x60;.
[**download_body**](EmailControllerApi#download_body) | **GET** /emails/{emailId}/body | Get email body as string. Returned as &#x60;plain/text&#x60; with content type header.
[**download_body_bytes**](EmailControllerApi#download_body_bytes) | **GET** /emails/{emailId}/body-bytes | Get email body in bytes. Returned as &#x60;octet-stream&#x60; with content type header.
[**forward_email**](EmailControllerApi#forward_email) | **POST** /emails/{emailId}/forward | Forward email to recipients
[**get_attachment_meta_data**](EmailControllerApi#get_attachment_meta_data) | **GET** /emails/{emailId}/attachments/{attachmentId}/metadata | Get email attachment metadata. This is the &#x60;contentType&#x60; and &#x60;contentLength&#x60; of an attachment. To get the individual attachments  use the &#x60;downloadAttachment&#x60; methods.
[**get_email**](EmailControllerApi#get_email) | **GET** /emails/{emailId} | Get hydrated email (headers and body)
[**get_email_attachments**](EmailControllerApi#get_email_attachments) | **GET** /emails/{emailId}/attachments | List attachment metadata for an email
[**get_email_codes**](EmailControllerApi#get_email_codes) | **POST** /emails/{emailId}/codes | Extract verification codes from an email
[**get_email_content_match**](EmailControllerApi#get_email_content_match) | **POST** /emails/{emailId}/contentMatch | Run regex against hydrated email body and return matches
[**get_email_content_part**](EmailControllerApi#get_email_content_part) | **GET** /emails/{emailId}/contentPart | Get email content part by content type
[**get_email_content_part_content**](EmailControllerApi#get_email_content_part_content) | **GET** /emails/{emailId}/contentPart/raw | Get multipart content part as raw response
[**get_email_count**](EmailControllerApi#get_email_count) | **GET** /emails/emails/count | Get email count
[**get_email_draft**](EmailControllerApi#get_email_draft) | **GET** /emails/drafts/{draftId} | Get an email draft
[**get_email_drafts**](EmailControllerApi#get_email_drafts) | **GET** /emails/drafts | List email drafts
[**get_email_html**](EmailControllerApi#get_email_html) | **GET** /emails/{emailId}/html | Get hydrated email HTML for browser rendering
[**get_email_html_json**](EmailControllerApi#get_email_html_json) | **GET** /emails/{emailId}/html/json | Get hydrated email HTML wrapped in JSON
[**get_email_html_query**](EmailControllerApi#get_email_html_query) | **GET** /emails/{emailId}/htmlQuery | Query hydrated HTML body and return matching text lines
[**get_email_links**](EmailControllerApi#get_email_links) | **GET** /emails/{emailId}/links | Extract links from an email HTML body
[**get_email_preview_html**](EmailControllerApi#get_email_preview_html) | **GET** /emails/{emailId}/preview | Get deprecated server-normalized email preview HTML
[**get_email_preview_ur_ls**](EmailControllerApi#get_email_preview_ur_ls) | **GET** /emails/{emailId}/urls | Get email URLs for viewing in browser or downloading
[**get_email_screenshot_as_base64**](EmailControllerApi#get_email_screenshot_as_base64) | **POST** /emails/{emailId}/screenshot/base64 | Take a screenshot of an email in a browser and return base64 encoded string
[**get_email_screenshot_as_binary**](EmailControllerApi#get_email_screenshot_as_binary) | **POST** /emails/{emailId}/screenshot/binary | Take a screenshot of an email in a browser
[**get_email_signature**](EmailControllerApi#get_email_signature) | **GET** /emails/{emailId}/signature | Extract signature from an inbound email
[**get_email_summary**](EmailControllerApi#get_email_summary) | **GET** /emails/{emailId}/summary | Get email summary (headers/metadata only)
[**get_email_text_lines**](EmailControllerApi#get_email_text_lines) | **GET** /emails/{emailId}/textLines | Extract normalized text lines from email body
[**get_email_thread**](EmailControllerApi#get_email_thread) | **GET** /emails/threads/{threadId} | Get email thread metadata by thread ID
[**get_email_thread_items**](EmailControllerApi#get_email_thread_items) | **GET** /emails/threads/{threadId}/items | Get messages in a specific email thread
[**get_email_threads**](EmailControllerApi#get_email_threads) | **GET** /emails/threads | List email threads in paginated form
[**get_emails_offset_paginated**](EmailControllerApi#get_emails_offset_paginated) | **GET** /emails/offset-paginated | Get all emails in all inboxes in paginated form. Email API list all.
[**get_emails_paginated**](EmailControllerApi#get_emails_paginated) | **GET** /emails | Get all emails in all inboxes in paginated form. Email API list all.
[**get_gravatar_url_for_email_address**](EmailControllerApi#get_gravatar_url_for_email_address) | **GET** /emails/gravatarFor | Get Gravatar URL for an email address
[**get_latest_email**](EmailControllerApi#get_latest_email) | **GET** /emails/latest | Get latest email in all inboxes. Most recently received.
[**get_latest_email_in_inbox1**](EmailControllerApi#get_latest_email_in_inbox1) | **GET** /emails/latestIn | Get latest email in an inbox. Use &#x60;WaitForController&#x60; to get emails that may not have arrived yet.
[**get_organization_emails_paginated**](EmailControllerApi#get_organization_emails_paginated) | **GET** /emails/organization | List organization-visible emails
[**get_raw_email_contents**](EmailControllerApi#get_raw_email_contents) | **GET** /emails/{emailId}/raw | Get raw email string. Returns unparsed raw SMTP message with headers and body.
[**get_raw_email_json**](EmailControllerApi#get_raw_email_json) | **GET** /emails/{emailId}/raw/json | Get raw email in JSON. Unparsed SMTP message in JSON wrapper format.
[**get_unread_email_count**](EmailControllerApi#get_unread_email_count) | **GET** /emails/unreadCount | Get unread email count
[**mark_all_as_read**](EmailControllerApi#mark_all_as_read) | **PATCH** /emails/read | Mark all emails as read or unread
[**mark_as_read**](EmailControllerApi#mark_as_read) | **PATCH** /emails/{emailId}/read | Mark an email as read or unread
[**reply_to_email**](EmailControllerApi#reply_to_email) | **PUT** /emails/{emailId} | Reply to an email
[**search_emails**](EmailControllerApi#search_emails) | **POST** /emails/search | Get all emails by search criteria. Return in paginated form.
[**send_email_draft**](EmailControllerApi#send_email_draft) | **POST** /emails/drafts/{draftId}/send | Send an email draft
[**send_email_source_optional**](EmailControllerApi#send_email_source_optional) | **POST** /emails | Send email
[**set_email_favourited**](EmailControllerApi#set_email_favourited) | **PUT** /emails/{emailId}/favourite | Set email favourited state
[**update_email_draft**](EmailControllerApi#update_email_draft) | **PATCH** /emails/drafts/{draftId} | Update an email draft
[**validate_email**](EmailControllerApi#validate_email) | **POST** /emails/{emailId}/validate | Validate email HTML contents


# **apply_imap_flag_operation**
> EmailPreview apply_imap_flag_operation(email_id => $email_id, imap_flag_operation_options => $imap_flag_operation_options)

Set IMAP flags associated with a message. Only supports '\\Seen' flag.

Applies RFC3501 IMAP flag operations on a message. Current implementation supports read/unread semantics via the `\\\\Seen` flag only.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | 
my $imap_flag_operation_options = MailSlurp::Object::ImapFlagOperationOptions->new(); # ImapFlagOperationOptions | 

eval { 
    my $result = $api_instance->apply_imap_flag_operation(email_id => $email_id, imap_flag_operation_options => $imap_flag_operation_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->apply_imap_flag_operation: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()|  | 
 **imap_flag_operation_options** | [**ImapFlagOperationOptions**](ImapFlagOperationOptions)|  | 

### Return type

[**EmailPreview**](EmailPreview)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **can_send**
> CanSendEmailResults can_send(inbox_id => $inbox_id, send_email_options => $send_email_options)

Check whether an email send would be accepted

Validates sender/inbox context and recipient eligibility before attempting a send. Useful for preflight checks in UI or test workflows.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $inbox_id = null; # string | ID of the inbox you want to send the email from
my $send_email_options = MailSlurp::Object::SendEmailOptions->new(); # SendEmailOptions | 

eval { 
    my $result = $api_instance->can_send(inbox_id => $inbox_id, send_email_options => $send_email_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->can_send: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **inbox_id** | [**string**]()| ID of the inbox you want to send the email from | 
 **send_email_options** | [**SendEmailOptions**](SendEmailOptions)|  | 

### Return type

[**CanSendEmailResults**](CanSendEmailResults)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **check_email_audit1**
> EmailAuditAnalysisResult check_email_audit1(email_id => $email_id)

Run aggregate email audit for a stored email

Runs the same message-level audit bundle used by the email audit dashboard in one request. Combines content checks, HTML validation, compatibility analysis, and reputation verdict rollup when available.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | 

eval { 
    my $result = $api_instance->check_email_audit1(email_id => $email_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->check_email_audit1: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()|  | 

### Return type

[**EmailAuditAnalysisResult**](EmailAuditAnalysisResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **check_email_body**
> CheckEmailBodyResults check_email_body(email_id => $email_id)

Check email body for broken links, images, and spelling issues

Runs content quality checks against hydrated email body content. This endpoint performs outbound HTTP checks for linked resources, so avoid use with sensitive or stateful URLs.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | 

eval { 
    my $result = $api_instance->check_email_body(email_id => $email_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->check_email_body: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()|  | 

### Return type

[**CheckEmailBodyResults**](CheckEmailBodyResults)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **check_email_body_feature_support**
> CheckEmailBodyFeatureSupportResults check_email_body_feature_support(email_id => $email_id)

Check client support for features used in a stored email body

Detects HTML/CSS features in the target email body and reports compatibility across major email clients and devices.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | 

eval { 
    my $result = $api_instance->check_email_body_feature_support(email_id => $email_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->check_email_body_feature_support: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()|  | 

### Return type

[**CheckEmailBodyFeatureSupportResults**](CheckEmailBodyFeatureSupportResults)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **check_email_client_support**
> CheckEmailClientSupportResults check_email_client_support(check_email_client_support_options => $check_email_client_support_options)

Check email-client support for a provided HTML body

Evaluates HTML/CSS features in the supplied body and reports support coverage across major email clients and platforms.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $check_email_client_support_options = MailSlurp::Object::CheckEmailClientSupportOptions->new(); # CheckEmailClientSupportOptions | 

eval { 
    my $result = $api_instance->check_email_client_support(check_email_client_support_options => $check_email_client_support_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->check_email_client_support: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **check_email_client_support_options** | [**CheckEmailClientSupportOptions**](CheckEmailClientSupportOptions)|  | 

### Return type

[**CheckEmailClientSupportResults**](CheckEmailClientSupportResults)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **create_email_audit_for_email**
> EmailAuditDto create_email_audit_for_email(email_id => $email_id)

Persist aggregate email audit for a stored email

Runs the aggregate audit bundle for the target email and stores the resulting audit record for later review and history tracking.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | 

eval { 
    my $result = $api_instance->create_email_audit_for_email(email_id => $email_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->create_email_audit_for_email: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()|  | 

### Return type

[**EmailAuditDto**](EmailAuditDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **create_email_draft**
> EmailDraftDto create_email_draft(send_email_options => $send_email_options, inbox_id => $inbox_id)

Create an email draft

Create a saved email draft using the same SendEmailOptions shape used for sending. Provide an inboxId query parameter or sendOptions.inboxId to choose the inbox the draft will send from. Draft creation does not send email and does not create a new inbox.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $send_email_options = MailSlurp::Object::SendEmailOptions->new(); # SendEmailOptions | 
my $inbox_id = null; # string | ID of the inbox you want to save the draft against

eval { 
    my $result = $api_instance->create_email_draft(send_email_options => $send_email_options, inbox_id => $inbox_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->create_email_draft: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **send_email_options** | [**SendEmailOptions**](SendEmailOptions)|  | 
 **inbox_id** | [**string**]()| ID of the inbox you want to save the draft against | [optional] 

### Return type

[**EmailDraftDto**](EmailDraftDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **delete_all_emails**
> delete_all_emails(created_at_since => $created_at_since, created_at_before => $created_at_before)

Delete all emails in all inboxes.

Deletes all emails for the authenticated account context. This operation is destructive and cannot be undone.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $created_at_since = DateTime->from_epoch(epoch => str2time('null')); # DateTime | Optional minimum email created-at timestamp to delete from.
my $created_at_before = DateTime->from_epoch(epoch => str2time('null')); # DateTime | Optional maximum email created-at timestamp to delete through.

eval { 
    $api_instance->delete_all_emails(created_at_since => $created_at_since, created_at_before => $created_at_before);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->delete_all_emails: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **created_at_since** | **DateTime**| Optional minimum email created-at timestamp to delete from. | [optional] 
 **created_at_before** | **DateTime**| Optional maximum email created-at timestamp to delete through. | [optional] 

### Return type

void (empty response body)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **delete_email**
> delete_email(email_id => $email_id)

Delete an email

Deletes a single email from account scope. Operation is destructive and not reversible.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | ID of email to delete

eval { 
    $api_instance->delete_email(email_id => $email_id);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->delete_email: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()| ID of email to delete | 

### Return type

void (empty response body)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **delete_email_draft**
> delete_email_draft(draft_id => $draft_id)

Delete an email draft

Delete a saved email draft without sending it.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $draft_id = null; # string | ID of draft

eval { 
    $api_instance->delete_email_draft(draft_id => $draft_id);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->delete_email_draft: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **draft_id** | [**string**]()| ID of draft | 

### Return type

void (empty response body)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **download_attachment**
> string download_attachment(email_id => $email_id, attachment_id => $attachment_id, api_key => $api_key)

Get email attachment bytes. Returned as `octet-stream` with content type header. If you have trouble with byte responses try the `downloadAttachmentBase64` response endpoints and convert the base 64 encoded content to a file or string.

Returns attachment bytes by attachment ID. Use attachment IDs from email payloads or attachment listing endpoints.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | ID of email
my $attachment_id = "attachment_id_example"; # string | ID of attachment
my $api_key = "api_key_example"; # string | Can pass apiKey in url for this request if you wish to download the file in a browser. Content type will be set to original content type of the attachment file. This is so that browsers can download the file correctly.

eval { 
    my $result = $api_instance->download_attachment(email_id => $email_id, attachment_id => $attachment_id, api_key => $api_key);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->download_attachment: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()| ID of email | 
 **attachment_id** | **string**| ID of attachment | 
 **api_key** | **string**| Can pass apiKey in url for this request if you wish to download the file in a browser. Content type will be set to original content type of the attachment file. This is so that browsers can download the file correctly. | [optional] 

### Return type

**string**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/octet-stream

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **download_attachment_base64**
> DownloadAttachmentDto download_attachment_base64(email_id => $email_id, attachment_id => $attachment_id)

Get email attachment as base64 encoded string as an alternative to binary responses. Decode the `base64FileContents` as a `utf-8` encoded string or array of bytes depending on the `contentType`.

Returns attachment payload as base64 in JSON. Useful for clients that cannot reliably consume binary streaming responses.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | ID of email
my $attachment_id = "attachment_id_example"; # string | ID of attachment

eval { 
    my $result = $api_instance->download_attachment_base64(email_id => $email_id, attachment_id => $attachment_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->download_attachment_base64: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()| ID of email | 
 **attachment_id** | **string**| ID of attachment | 

### Return type

[**DownloadAttachmentDto**](DownloadAttachmentDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **download_body**
> string download_body(email_id => $email_id)

Get email body as string. Returned as `plain/text` with content type header.

Returns hydrated email body text as a string with content type aligned to the underlying body format.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | ID of email

eval { 
    my $result = $api_instance->download_body(email_id => $email_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->download_body: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()| ID of email | 

### Return type

**string**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, text/html

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **download_body_bytes**
> string download_body_bytes(email_id => $email_id)

Get email body in bytes. Returned as `octet-stream` with content type header.

Streams hydrated email body bytes with content type derived from the message body format.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | ID of email

eval { 
    my $result = $api_instance->download_body_bytes(email_id => $email_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->download_body_bytes: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()| ID of email | 

### Return type

**string**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/octet-stream

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **forward_email**
> SentEmailDto forward_email(email_id => $email_id, forward_email_options => $forward_email_options)

Forward email to recipients

Forwards an existing email to new recipients. Uses the owning inbox context unless overridden by allowed sender options.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | ID of email
my $forward_email_options = MailSlurp::Object::ForwardEmailOptions->new(); # ForwardEmailOptions | 

eval { 
    my $result = $api_instance->forward_email(email_id => $email_id, forward_email_options => $forward_email_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->forward_email: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()| ID of email | 
 **forward_email_options** | [**ForwardEmailOptions**](ForwardEmailOptions)|  | 

### Return type

[**SentEmailDto**](SentEmailDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_attachment_meta_data**
> AttachmentMetaData get_attachment_meta_data(email_id => $email_id, attachment_id => $attachment_id)

Get email attachment metadata. This is the `contentType` and `contentLength` of an attachment. To get the individual attachments  use the `downloadAttachment` methods.

Returns metadata for a specific attachment ID (name, content type, and size fields).

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | ID of email
my $attachment_id = "attachment_id_example"; # string | ID of attachment

eval { 
    my $result = $api_instance->get_attachment_meta_data(email_id => $email_id, attachment_id => $attachment_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->get_attachment_meta_data: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()| ID of email | 
 **attachment_id** | **string**| ID of attachment | 

### Return type

[**AttachmentMetaData**](AttachmentMetaData)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_email**
> Email get_email(email_id => $email_id)

Get hydrated email (headers and body)

Returns parsed email content including headers and body fields. Accessing hydrated content may mark the email as read depending on read-state rules.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | 

eval { 
    my $result = $api_instance->get_email(email_id => $email_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->get_email: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()|  | 

### Return type

[**Email**](Email)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_email_attachments**
> ARRAY[AttachmentMetaData] get_email_attachments(email_id => $email_id)

List attachment metadata for an email

Returns metadata for all attachment IDs associated with the email (name, content type, size, and IDs).

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | ID of email

eval { 
    my $result = $api_instance->get_email_attachments(email_id => $email_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->get_email_attachments: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()| ID of email | 

### Return type

[**ARRAY[AttachmentMetaData]**](AttachmentMetaData)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_email_codes**
> ExtractCodesResult get_email_codes(email_id => $email_id, extract_codes_options => $extract_codes_options)

Extract verification codes from an email

Extracts one-time passcodes and similar tokens from email content using the selected extraction method and fallback options.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | ID of email to extract codes from
my $extract_codes_options = MailSlurp::Object::ExtractCodesOptions->new(); # ExtractCodesOptions | 

eval { 
    my $result = $api_instance->get_email_codes(email_id => $email_id, extract_codes_options => $extract_codes_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->get_email_codes: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()| ID of email to extract codes from | 
 **extract_codes_options** | [**ExtractCodesOptions**](ExtractCodesOptions)|  | [optional] 

### Return type

[**ExtractCodesResult**](ExtractCodesResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_email_content_match**
> EmailContentMatchResult get_email_content_match(email_id => $email_id, content_match_options => $content_match_options)

Run regex against hydrated email body and return matches

Executes a Java regex pattern over hydrated email body text and returns the full match plus capture groups. Pattern syntax follows Java `Pattern` rules.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | ID of email to match against
my $content_match_options = MailSlurp::Object::ContentMatchOptions->new(); # ContentMatchOptions | 

eval { 
    my $result = $api_instance->get_email_content_match(email_id => $email_id, content_match_options => $content_match_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->get_email_content_match: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()| ID of email to match against | 
 **content_match_options** | [**ContentMatchOptions**](ContentMatchOptions)|  | 

### Return type

[**EmailContentMatchResult**](EmailContentMatchResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_email_content_part**
> EmailContentPartResult get_email_content_part(email_id => $email_id, content_type => $content_type, strict => $strict, index => $index)

Get email content part by content type

Extracts one MIME body part by `contentType` and optional `index`, returned in a structured DTO with metadata.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | ID of email to match against
my $content_type = "content_type_example"; # string | Content type
my $strict = null; # boolean | Strict content type match
my $index = 56; # int | Index of content type part if multiple

eval { 
    my $result = $api_instance->get_email_content_part(email_id => $email_id, content_type => $content_type, strict => $strict, index => $index);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->get_email_content_part: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()| ID of email to match against | 
 **content_type** | **string**| Content type | 
 **strict** | **boolean**| Strict content type match | [optional] 
 **index** | **int**| Index of content type part if multiple | [optional] 

### Return type

[**EmailContentPartResult**](EmailContentPartResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json;charset=UTF-8, application/json; charset=UTF-8

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_email_content_part_content**
> string get_email_content_part_content(email_id => $email_id, content_type => $content_type, strict => $strict, index => $index)

Get multipart content part as raw response

Extracts one MIME body part by `contentType` and optional `index`, and returns raw content with matching response content type when valid.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | ID of email to match against
my $content_type = "content_type_example"; # string | Content type
my $strict = null; # boolean | Strict content type match
my $index = 56; # int | Index of content type part if multiple. Starts from 0 and applies to the result list after selecting for your content type. Content type parts are sorted by order found in original MIME message.

eval { 
    my $result = $api_instance->get_email_content_part_content(email_id => $email_id, content_type => $content_type, strict => $strict, index => $index);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->get_email_content_part_content: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()| ID of email to match against | 
 **content_type** | **string**| Content type | 
 **strict** | **boolean**| Strict content type match | [optional] 
 **index** | **int**| Index of content type part if multiple. Starts from 0 and applies to the result list after selecting for your content type. Content type parts are sorted by order found in original MIME message. | [optional] 

### Return type

**string**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_email_count**
> CountDto get_email_count(inbox_id => $inbox_id)

Get email count

Returns total email count for the authenticated user, or count scoped to a specific inbox when `inboxId` is provided.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $inbox_id = null; # string | 

eval { 
    my $result = $api_instance->get_email_count(inbox_id => $inbox_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->get_email_count: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **inbox_id** | [**string**]()|  | [optional] 

### Return type

[**CountDto**](CountDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_email_draft**
> EmailDraftDto get_email_draft(draft_id => $draft_id)

Get an email draft

Get a saved email draft including the full SendEmailOptions payload.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $draft_id = null; # string | ID of draft

eval { 
    my $result = $api_instance->get_email_draft(draft_id => $draft_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->get_email_draft: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **draft_id** | [**string**]()| ID of draft | 

### Return type

[**EmailDraftDto**](EmailDraftDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_email_drafts**
> PageEmailDraftProjection get_email_drafts(inbox_id => $inbox_id, page => $page, size => $size, sort => $sort)

List email drafts

List saved email drafts for the authenticated user, optionally filtered by inbox.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $inbox_id = null; # string | Optional inbox filter
my $page = 0; # int | Optional page index in draft pagination
my $size = 20; # int | Optional page size in draft pagination
my $sort = 'ASC'; # string | Optional createdAt sort direction ASC or DESC

eval { 
    my $result = $api_instance->get_email_drafts(inbox_id => $inbox_id, page => $page, size => $size, sort => $sort);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->get_email_drafts: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **inbox_id** | [**string**]()| Optional inbox filter | [optional] 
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

# **get_email_html**
> string get_email_html(email_id => $email_id, replace_cid_images => $replace_cid_images)

Get hydrated email HTML for browser rendering

Returns hydrated HTML body directly with `text/html` content type. Supports temporary access/browser usage and optional CID replacement for inline asset rendering.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | 
my $replace_cid_images = false; # boolean | 

eval { 
    my $result = $api_instance->get_email_html(email_id => $email_id, replace_cid_images => $replace_cid_images);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->get_email_html: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()|  | 
 **replace_cid_images** | **boolean**|  | [optional] [default to false]

### Return type

**string**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/html;charset=utf-8, text/html

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_email_html_json**
> EmailHtmlDto get_email_html_json(email_id => $email_id, replace_cid_images => $replace_cid_images)

Get hydrated email HTML wrapped in JSON

Returns hydrated HTML body and subject in a JSON DTO. Useful for API clients that need structured response payloads instead of raw HTML responses.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | 
my $replace_cid_images = false; # boolean | 

eval { 
    my $result = $api_instance->get_email_html_json(email_id => $email_id, replace_cid_images => $replace_cid_images);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->get_email_html_json: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()|  | 
 **replace_cid_images** | **boolean**|  | [optional] [default to false]

### Return type

[**EmailHtmlDto**](EmailHtmlDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_email_html_query**
> EmailTextLinesResult get_email_html_query(email_id => $email_id, html_selector => $html_selector)

Query hydrated HTML body and return matching text lines

Applies a JSoup/CSS selector to hydrated HTML email body and returns matching text lines.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | ID of email to perform HTML query on
my $html_selector = "html_selector_example"; # string | HTML selector to search for. Uses JQuery/JSoup/CSS style selector like '.my-div' to match content. See https://jsoup.org/apidocs/org/jsoup/select/Selector.html for more information.

eval { 
    my $result = $api_instance->get_email_html_query(email_id => $email_id, html_selector => $html_selector);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->get_email_html_query: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()| ID of email to perform HTML query on | 
 **html_selector** | **string**| HTML selector to search for. Uses JQuery/JSoup/CSS style selector like &#39;.my-div&#39; to match content. See https://jsoup.org/apidocs/org/jsoup/select/Selector.html for more information. | 

### Return type

[**EmailTextLinesResult**](EmailTextLinesResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_email_links**
> EmailLinksResult get_email_links(email_id => $email_id, selector => $selector)

Extract links from an email HTML body

Parses HTML content and extracts link URLs (`href`), each listed once in the order it first appears. For non-HTML emails this endpoint returns a validation error.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | ID of email to fetch text for
my $selector = "selector_example"; # string | Optional HTML query selector for links

eval { 
    my $result = $api_instance->get_email_links(email_id => $email_id, selector => $selector);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->get_email_links: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()| ID of email to fetch text for | 
 **selector** | **string**| Optional HTML query selector for links | [optional] 

### Return type

[**EmailLinksResult**](EmailLinksResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_email_preview_html**
> EmailPreviewHtmlDto get_email_preview_html(email_id => $email_id, replace_cid_images => $replace_cid_images, link_behavior => $link_behavior)

Get deprecated server-normalized email preview HTML

Returns a server-normalized preview document with active content removed and restrictive browser metadata. This representation can normalize malformed email layout and is deprecated for fidelity-sensitive rendering. Fetch the original HTML source and apply link hardening inside an opaque-origin browser sandbox instead.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | 
my $replace_cid_images = true; # boolean | 
my $link_behavior = 'PRESERVE'; # string | 

eval { 
    my $result = $api_instance->get_email_preview_html(email_id => $email_id, replace_cid_images => $replace_cid_images, link_behavior => $link_behavior);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->get_email_preview_html: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()|  | 
 **replace_cid_images** | **boolean**|  | [optional] [default to true]
 **link_behavior** | **string**|  | [optional] [default to &#39;PRESERVE&#39;]

### Return type

[**EmailPreviewHtmlDto**](EmailPreviewHtmlDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_email_preview_ur_ls**
> EmailPreviewUrls get_email_preview_ur_ls(email_id => $email_id)

Get email URLs for viewing in browser or downloading

Returns precomputed URLs for preview and raw message access for the specified email.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | 

eval { 
    my $result = $api_instance->get_email_preview_ur_ls(email_id => $email_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->get_email_preview_ur_ls: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()|  | 

### Return type

[**EmailPreviewUrls**](EmailPreviewUrls)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_email_screenshot_as_base64**
> EmailScreenshotResult get_email_screenshot_as_base64(email_id => $email_id, get_email_screenshot_options => $get_email_screenshot_options)

Take a screenshot of an email in a browser and return base64 encoded string

Renders the email in a browser engine and returns PNG data as base64. Useful for APIs and dashboards that cannot easily stream binary responses.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | 
my $get_email_screenshot_options = MailSlurp::Object::GetEmailScreenshotOptions->new(); # GetEmailScreenshotOptions | 

eval { 
    my $result = $api_instance->get_email_screenshot_as_base64(email_id => $email_id, get_email_screenshot_options => $get_email_screenshot_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->get_email_screenshot_as_base64: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()|  | 
 **get_email_screenshot_options** | [**GetEmailScreenshotOptions**](GetEmailScreenshotOptions)|  | 

### Return type

[**EmailScreenshotResult**](EmailScreenshotResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_email_screenshot_as_binary**
> get_email_screenshot_as_binary(email_id => $email_id, get_email_screenshot_options => $get_email_screenshot_options)

Take a screenshot of an email in a browser

Renders the email in a browser engine and returns PNG bytes. Intended for visual QA and rendering regression checks.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | 
my $get_email_screenshot_options = MailSlurp::Object::GetEmailScreenshotOptions->new(); # GetEmailScreenshotOptions | 

eval { 
    $api_instance->get_email_screenshot_as_binary(email_id => $email_id, get_email_screenshot_options => $get_email_screenshot_options);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->get_email_screenshot_as_binary: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()|  | 
 **get_email_screenshot_options** | [**GetEmailScreenshotOptions**](GetEmailScreenshotOptions)|  | 

### Return type

void (empty response body)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_email_signature**
> EmailSignatureParseResult get_email_signature(email_id => $email_id)

Extract signature from an inbound email

Attempts to parse a sender signature block from an email body. Uses raw MIME content parts when possible and falls back to hydrated body parsing. This is heuristic and may not be accurate for all email clients or formats.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | ID of email to extract signature from

eval { 
    my $result = $api_instance->get_email_signature(email_id => $email_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->get_email_signature: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()| ID of email to extract signature from | 

### Return type

[**EmailSignatureParseResult**](EmailSignatureParseResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_email_summary**
> EmailPreview get_email_summary(email_id => $email_id, decode => $decode)

Get email summary (headers/metadata only)

Returns lightweight metadata and headers for an email. Use `getEmail` for hydrated body content or `getRawEmail` for original SMTP content.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | 
my $decode = null; # boolean | Deprecated and ignored. Retained for backwards compatibility.

eval { 
    my $result = $api_instance->get_email_summary(email_id => $email_id, decode => $decode);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->get_email_summary: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()|  | 
 **decode** | **boolean**| Deprecated and ignored. Retained for backwards compatibility. | [optional] 

### Return type

[**EmailPreview**](EmailPreview)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_email_text_lines**
> EmailTextLinesResult get_email_text_lines(email_id => $email_id, decode_html_entities => $decode_html_entities, line_separator => $line_separator)

Extract normalized text lines from email body

Converts email body content to line-based plain text with optional HTML entity decoding and custom line separator. Text from adjacent HTML blocks with no whitespace between them starts a new line.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | ID of email to fetch text for
my $decode_html_entities = null; # boolean | Decode HTML entities
my $line_separator = "line_separator_example"; # string | Line separator character

eval { 
    my $result = $api_instance->get_email_text_lines(email_id => $email_id, decode_html_entities => $decode_html_entities, line_separator => $line_separator);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->get_email_text_lines: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()| ID of email to fetch text for | 
 **decode_html_entities** | **boolean**| Decode HTML entities | [optional] 
 **line_separator** | **string**| Line separator character | [optional] 

### Return type

[**EmailTextLinesResult**](EmailTextLinesResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_email_thread**
> EmailThreadDto get_email_thread(thread_id => $thread_id)

Get email thread metadata by thread ID

Returns thread metadata built from RFC 5322 `Message-ID`, `In-Reply-To`, and `References` headers. Use `getEmailThreadItems` to fetch the thread messages.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $thread_id = null; # string | 

eval { 
    my $result = $api_instance->get_email_thread(thread_id => $thread_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->get_email_thread: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **thread_id** | [**string**]()|  | 

### Return type

[**EmailThreadDto**](EmailThreadDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_email_thread_items**
> EmailThreadItemsDto get_email_thread_items(thread_id => $thread_id, sort => $sort)

Get messages in a specific email thread

Returns all messages in a thread ordered by `createdAt` using the requested sort direction.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $thread_id = null; # string | 
my $sort = 'ASC'; # string | Optional createdAt sort direction ASC or DESC

eval { 
    my $result = $api_instance->get_email_thread_items(thread_id => $thread_id, sort => $sort);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->get_email_thread_items: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **thread_id** | [**string**]()|  | 
 **sort** | **string**| Optional createdAt sort direction ASC or DESC | [optional] [default to &#39;ASC&#39;]

### Return type

[**EmailThreadItemsDto**](EmailThreadItemsDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_email_threads**
> PageEmailThreadProjection get_email_threads(html_selector => $html_selector, inbox_id => $inbox_id, page => $page, size => $size, sort => $sort, search_filter => $search_filter, since => $since, before => $before)

List email threads in paginated form

Lists conversation threads inferred from `Message-ID`, `In-Reply-To`, and `References`. Supports filtering by inbox, search text, and time range.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $html_selector = null; # string | Optional inbox filter. Query parameter name is `htmlSelector` for legacy compatibility.
my $inbox_id = null; # string | Optional inbox filter.
my $page = 0; # int | Optional page index in email thread pagination
my $size = 20; # int | Optional page size in email thread pagination. Maximum size is 100. Use page index and sort to page through larger results
my $sort = 'ASC'; # string | Optional createdAt sort direction ASC or DESC
my $search_filter = "search_filter_example"; # string | Optional search filter search filter for email threads.
my $since = DateTime->from_epoch(epoch => str2time('null')); # DateTime | Optional filter email threads created since time
my $before = DateTime->from_epoch(epoch => str2time('null')); # DateTime | Optional filter emails threads created before given date time

eval { 
    my $result = $api_instance->get_email_threads(html_selector => $html_selector, inbox_id => $inbox_id, page => $page, size => $size, sort => $sort, search_filter => $search_filter, since => $since, before => $before);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->get_email_threads: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **html_selector** | [**string**]()| Optional inbox filter. Query parameter name is &#x60;htmlSelector&#x60; for legacy compatibility. | [optional] 
 **inbox_id** | [**string**]()| Optional inbox filter. | [optional] 
 **page** | **int**| Optional page index in email thread pagination | [optional] [default to 0]
 **size** | **int**| Optional page size in email thread pagination. Maximum size is 100. Use page index and sort to page through larger results | [optional] [default to 20]
 **sort** | **string**| Optional createdAt sort direction ASC or DESC | [optional] [default to &#39;ASC&#39;]
 **search_filter** | **string**| Optional search filter search filter for email threads. | [optional] 
 **since** | **DateTime**| Optional filter email threads created since time | [optional] 
 **before** | **DateTime**| Optional filter emails threads created before given date time | [optional] 

### Return type

[**PageEmailThreadProjection**](PageEmailThreadProjection)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_emails_offset_paginated**
> PageEmailProjection get_emails_offset_paginated(inbox_id => $inbox_id, page => $page, size => $size, sort => $sort, unread_only => $unread_only, search_filter => $search_filter, since => $since, before => $before, favourited => $favourited, sync_connectors => $sync_connectors, plus_address_id => $plus_address_id, include => $include)

Get all emails in all inboxes in paginated form. Email API list all.

Offset-style pagination endpoint for listing emails across inboxes. Supports inbox filters, unread-only, search, date boundaries, favourites, connector sync, plus-address filtering, and explicit include IDs.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $inbox_id = [("null")]; # ARRAY[string] | Optional inbox ids to filter by. Can be repeated. By default will use all inboxes belonging to your account.
my $page = 0; # int | Optional page index in email list pagination
my $size = 20; # int | Optional page size in email list pagination. Maximum size is 100. Use page index and sort to page through larger results
my $sort = 'ASC'; # string | Optional createdAt sort direction ASC or DESC
my $unread_only = false; # boolean | Optional filter for unread emails only. All emails are considered unread until they are viewed in the dashboard or requested directly
my $search_filter = "search_filter_example"; # string | Optional search filter. Matches email ID, inbox ID, sender address, subject, receiving inbox email address, receiving plus-address full address, or plus-address suffix. Pasted email address tokens are normalized before matching.
my $since = DateTime->from_epoch(epoch => str2time('null')); # DateTime | Optional filter emails received after given date time
my $before = DateTime->from_epoch(epoch => str2time('null')); # DateTime | Optional filter emails received before given date time
my $favourited = null; # boolean | Optional filter emails that are favourited
my $sync_connectors = null; # boolean | Sync connectors
my $plus_address_id = null; # string | Optional plus address ID filter
my $include = [("null")]; # ARRAY[string] | Optional list of IDs to include in result

eval { 
    my $result = $api_instance->get_emails_offset_paginated(inbox_id => $inbox_id, page => $page, size => $size, sort => $sort, unread_only => $unread_only, search_filter => $search_filter, since => $since, before => $before, favourited => $favourited, sync_connectors => $sync_connectors, plus_address_id => $plus_address_id, include => $include);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->get_emails_offset_paginated: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **inbox_id** | [**ARRAY[string]**](string)| Optional inbox ids to filter by. Can be repeated. By default will use all inboxes belonging to your account. | [optional] 
 **page** | **int**| Optional page index in email list pagination | [optional] [default to 0]
 **size** | **int**| Optional page size in email list pagination. Maximum size is 100. Use page index and sort to page through larger results | [optional] [default to 20]
 **sort** | **string**| Optional createdAt sort direction ASC or DESC | [optional] [default to &#39;ASC&#39;]
 **unread_only** | **boolean**| Optional filter for unread emails only. All emails are considered unread until they are viewed in the dashboard or requested directly | [optional] [default to false]
 **search_filter** | **string**| Optional search filter. Matches email ID, inbox ID, sender address, subject, receiving inbox email address, receiving plus-address full address, or plus-address suffix. Pasted email address tokens are normalized before matching. | [optional] 
 **since** | **DateTime**| Optional filter emails received after given date time | [optional] 
 **before** | **DateTime**| Optional filter emails received before given date time | [optional] 
 **favourited** | **boolean**| Optional filter emails that are favourited | [optional] 
 **sync_connectors** | **boolean**| Sync connectors | [optional] 
 **plus_address_id** | [**string**]()| Optional plus address ID filter | [optional] 
 **include** | [**ARRAY[string]**](string)| Optional list of IDs to include in result | [optional] 

### Return type

[**PageEmailProjection**](PageEmailProjection)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_emails_paginated**
> PageEmailProjection get_emails_paginated(inbox_id => $inbox_id, page => $page, size => $size, sort => $sort, unread_only => $unread_only, search_filter => $search_filter, since => $since, before => $before, sync_connectors => $sync_connectors, plus_address_id => $plus_address_id, favourited => $favourited)

Get all emails in all inboxes in paginated form. Email API list all.

Primary paginated email listing endpoint. Returns emails across inboxes with support for inbox filters, unread-only, search, date boundaries, favourites, connector sync, and plus-address filtering.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $inbox_id = [("null")]; # ARRAY[string] | Optional inbox ids to filter by. Can be repeated. By default will use all inboxes belonging to your account.
my $page = 0; # int | Optional page index in email list pagination
my $size = 20; # int | Optional page size in email list pagination. Maximum size is 100. Use page index and sort to page through larger results
my $sort = 'ASC'; # string | Optional createdAt sort direction ASC or DESC
my $unread_only = false; # boolean | Optional filter for unread emails only. All emails are considered unread until they are viewed in the dashboard or requested directly
my $search_filter = "search_filter_example"; # string | Optional search filter. Matches email ID, inbox ID, sender address, subject, receiving inbox email address, receiving plus-address full address, or plus-address suffix. Pasted email address tokens are normalized before matching.
my $since = DateTime->from_epoch(epoch => str2time('null')); # DateTime | Optional filter emails received after given date time. If unset will use time 24hours prior to now.
my $before = DateTime->from_epoch(epoch => str2time('null')); # DateTime | Optional filter emails received before given date time
my $sync_connectors = null; # boolean | Sync connectors
my $plus_address_id = null; # string | Optional plus address ID filter
my $favourited = null; # boolean | Optional filter emails that are favourited

eval { 
    my $result = $api_instance->get_emails_paginated(inbox_id => $inbox_id, page => $page, size => $size, sort => $sort, unread_only => $unread_only, search_filter => $search_filter, since => $since, before => $before, sync_connectors => $sync_connectors, plus_address_id => $plus_address_id, favourited => $favourited);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->get_emails_paginated: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **inbox_id** | [**ARRAY[string]**](string)| Optional inbox ids to filter by. Can be repeated. By default will use all inboxes belonging to your account. | [optional] 
 **page** | **int**| Optional page index in email list pagination | [optional] [default to 0]
 **size** | **int**| Optional page size in email list pagination. Maximum size is 100. Use page index and sort to page through larger results | [optional] [default to 20]
 **sort** | **string**| Optional createdAt sort direction ASC or DESC | [optional] [default to &#39;ASC&#39;]
 **unread_only** | **boolean**| Optional filter for unread emails only. All emails are considered unread until they are viewed in the dashboard or requested directly | [optional] [default to false]
 **search_filter** | **string**| Optional search filter. Matches email ID, inbox ID, sender address, subject, receiving inbox email address, receiving plus-address full address, or plus-address suffix. Pasted email address tokens are normalized before matching. | [optional] 
 **since** | **DateTime**| Optional filter emails received after given date time. If unset will use time 24hours prior to now. | [optional] 
 **before** | **DateTime**| Optional filter emails received before given date time | [optional] 
 **sync_connectors** | **boolean**| Sync connectors | [optional] 
 **plus_address_id** | [**string**]()| Optional plus address ID filter | [optional] 
 **favourited** | **boolean**| Optional filter emails that are favourited | [optional] 

### Return type

[**PageEmailProjection**](PageEmailProjection)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_gravatar_url_for_email_address**
> GravatarUrl get_gravatar_url_for_email_address(email_address => $email_address, size => $size)

Get Gravatar URL for an email address

Builds a Gravatar image URL from the provided email address and optional size. This endpoint does not fetch image bytes; it only returns the computed URL.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_address = "email_address_example"; # string | 
my $size = "size_example"; # string | 

eval { 
    my $result = $api_instance->get_gravatar_url_for_email_address(email_address => $email_address, size => $size);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->get_gravatar_url_for_email_address: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_address** | **string**|  | 
 **size** | **string**|  | [optional] 

### Return type

[**GravatarUrl**](GravatarUrl)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_latest_email**
> Email get_latest_email(inbox_ids => $inbox_ids)

Get latest email in all inboxes. Most recently received.

Returns the most recently received email across all inboxes or an optional subset of inbox IDs.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $inbox_ids = [("null")]; # ARRAY[string] | Optional set of inboxes to filter by. Only get the latest email from these inbox IDs. If not provided will search across all inboxes

eval { 
    my $result = $api_instance->get_latest_email(inbox_ids => $inbox_ids);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->get_latest_email: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **inbox_ids** | [**ARRAY[string]**](string)| Optional set of inboxes to filter by. Only get the latest email from these inbox IDs. If not provided will search across all inboxes | [optional] 

### Return type

[**Email**](Email)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_latest_email_in_inbox1**
> Email get_latest_email_in_inbox1(inbox_id => $inbox_id)

Get latest email in an inbox. Use `WaitForController` to get emails that may not have arrived yet.

Returns the newest email for the specified inbox ID. For polling/wait semantics use wait endpoints.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $inbox_id = null; # string | ID of the inbox you want to get the latest email from

eval { 
    my $result = $api_instance->get_latest_email_in_inbox1(inbox_id => $inbox_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->get_latest_email_in_inbox1: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **inbox_id** | [**string**]()| ID of the inbox you want to get the latest email from | 

### Return type

[**Email**](Email)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_organization_emails_paginated**
> PageEmailProjection get_organization_emails_paginated(inbox_id => $inbox_id, page => $page, size => $size, sort => $sort, unread_only => $unread_only, search_filter => $search_filter, since => $since, before => $before, sync_connectors => $sync_connectors, favourited => $favourited, plus_address_id => $plus_address_id)

List organization-visible emails

Returns paginated emails visible through organization/team access. Supports inbox filtering, unread-only filtering, search, favourites, plus-address filtering, and optional connector sync.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $inbox_id = [("null")]; # ARRAY[string] | Optional inbox ids to filter by. Can be repeated. By default will use all inboxes belonging to your account.
my $page = 0; # int | Optional page index in email list pagination
my $size = 20; # int | Optional page size in email list pagination. Maximum size is 100. Use page index and sort to page through larger results
my $sort = 'ASC'; # string | Optional createdAt sort direction ASC or DESC
my $unread_only = false; # boolean | Optional filter for unread emails only. All emails are considered unread until they are viewed in the dashboard or requested directly
my $search_filter = "search_filter_example"; # string | Optional search filter. Matches email ID, inbox ID, sender address, subject, receiving inbox email address, receiving plus-address full address, or plus-address suffix. Pasted email address tokens are normalized before matching.
my $since = DateTime->from_epoch(epoch => str2time('null')); # DateTime | Optional filter emails received after given date time. If unset will use time 24hours prior to now.
my $before = DateTime->from_epoch(epoch => str2time('null')); # DateTime | Optional filter emails received before given date time
my $sync_connectors = null; # boolean | Sync connectors
my $favourited = null; # boolean | Search only favorited emails
my $plus_address_id = null; # string | Optional plus address ID filter

eval { 
    my $result = $api_instance->get_organization_emails_paginated(inbox_id => $inbox_id, page => $page, size => $size, sort => $sort, unread_only => $unread_only, search_filter => $search_filter, since => $since, before => $before, sync_connectors => $sync_connectors, favourited => $favourited, plus_address_id => $plus_address_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->get_organization_emails_paginated: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **inbox_id** | [**ARRAY[string]**](string)| Optional inbox ids to filter by. Can be repeated. By default will use all inboxes belonging to your account. | [optional] 
 **page** | **int**| Optional page index in email list pagination | [optional] [default to 0]
 **size** | **int**| Optional page size in email list pagination. Maximum size is 100. Use page index and sort to page through larger results | [optional] [default to 20]
 **sort** | **string**| Optional createdAt sort direction ASC or DESC | [optional] [default to &#39;ASC&#39;]
 **unread_only** | **boolean**| Optional filter for unread emails only. All emails are considered unread until they are viewed in the dashboard or requested directly | [optional] [default to false]
 **search_filter** | **string**| Optional search filter. Matches email ID, inbox ID, sender address, subject, receiving inbox email address, receiving plus-address full address, or plus-address suffix. Pasted email address tokens are normalized before matching. | [optional] 
 **since** | **DateTime**| Optional filter emails received after given date time. If unset will use time 24hours prior to now. | [optional] 
 **before** | **DateTime**| Optional filter emails received before given date time | [optional] 
 **sync_connectors** | **boolean**| Sync connectors | [optional] 
 **favourited** | **boolean**| Search only favorited emails | [optional] 
 **plus_address_id** | [**string**]()| Optional plus address ID filter | [optional] 

### Return type

[**PageEmailProjection**](PageEmailProjection)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_raw_email_contents**
> get_raw_email_contents(email_id => $email_id)

Get raw email string. Returns unparsed raw SMTP message with headers and body.

Returns the original unparsed SMTP/MIME message as `text/plain`. Use JSON variant if your client expects JSON transport.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | ID of email

eval { 
    $api_instance->get_raw_email_contents(email_id => $email_id);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->get_raw_email_contents: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()| ID of email | 

### Return type

void (empty response body)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_raw_email_json**
> RawEmailJson get_raw_email_json(email_id => $email_id)

Get raw email in JSON. Unparsed SMTP message in JSON wrapper format.

Returns the original unparsed SMTP/MIME message wrapped in a JSON DTO for API clients that avoid plain-text stream responses.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | ID of email

eval { 
    my $result = $api_instance->get_raw_email_json(email_id => $email_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->get_raw_email_json: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()| ID of email | 

### Return type

[**RawEmailJson**](RawEmailJson)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_unread_email_count**
> UnreadCount get_unread_email_count(inbox_id => $inbox_id)

Get unread email count

Returns unread email count. An email is considered read after dashboard/API retrieval depending on your read workflow.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $inbox_id = null; # string | Inbox ID filter for unread count scope

eval { 
    my $result = $api_instance->get_unread_email_count(inbox_id => $inbox_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->get_unread_email_count: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **inbox_id** | [**string**]()| Inbox ID filter for unread count scope | [optional] 

### Return type

[**UnreadCount**](UnreadCount)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **mark_all_as_read**
> mark_all_as_read(read => $read, inbox_id => $inbox_id)

Mark all emails as read or unread

Sets read state for all emails, optionally scoped to one inbox. Use `read=false` to reset unread state in bulk.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $read = true; # boolean | What value to assign to email read property. Default true.
my $inbox_id = null; # string | Optional inbox ID filter

eval { 
    $api_instance->mark_all_as_read(read => $read, inbox_id => $inbox_id);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->mark_all_as_read: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **read** | **boolean**| What value to assign to email read property. Default true. | [optional] [default to true]
 **inbox_id** | [**string**]()| Optional inbox ID filter | [optional] 

### Return type

void (empty response body)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **mark_as_read**
> EmailPreview mark_as_read(email_id => $email_id, read => $read)

Mark an email as read or unread

Sets read state for one email. Useful when implementing custom mailbox workflows that treat viewed messages as unread.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | 
my $read = true; # boolean | What value to assign to email read property. Default true.

eval { 
    my $result = $api_instance->mark_as_read(email_id => $email_id, read => $read);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->mark_as_read: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()|  | 
 **read** | **boolean**| What value to assign to email read property. Default true. | [optional] [default to true]

### Return type

[**EmailPreview**](EmailPreview)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **reply_to_email**
> SentEmailDto reply_to_email(email_id => $email_id, reply_to_email_options => $reply_to_email_options)

Reply to an email

Sends a reply using the original conversation context (subject/thread headers). Reply target resolution honors sender/reply-to semantics.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | ID of the email that should be replied to
my $reply_to_email_options = MailSlurp::Object::ReplyToEmailOptions->new(); # ReplyToEmailOptions | 

eval { 
    my $result = $api_instance->reply_to_email(email_id => $email_id, reply_to_email_options => $reply_to_email_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->reply_to_email: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()| ID of the email that should be replied to | 
 **reply_to_email_options** | [**ReplyToEmailOptions**](ReplyToEmailOptions)|  | 

### Return type

[**SentEmailDto**](SentEmailDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **search_emails**
> PageEmailProjection search_emails(search_emails_options => $search_emails_options, sync_connectors => $sync_connectors, favourited => $favourited, plus_address_id => $plus_address_id)

Get all emails by search criteria. Return in paginated form.

Searches emails by email ID, inbox ID, sender address, subject, receiving inbox address, or receiving plus-address.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $search_emails_options = MailSlurp::Object::SearchEmailsOptions->new(); # SearchEmailsOptions | 
my $sync_connectors = null; # boolean | Sync connectors
my $favourited = null; # boolean | Search only favourited emails
my $plus_address_id = null; # string | Optional plus address ID filter

eval { 
    my $result = $api_instance->search_emails(search_emails_options => $search_emails_options, sync_connectors => $sync_connectors, favourited => $favourited, plus_address_id => $plus_address_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->search_emails: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **search_emails_options** | [**SearchEmailsOptions**](SearchEmailsOptions)|  | 
 **sync_connectors** | **boolean**| Sync connectors | [optional] 
 **favourited** | **boolean**| Search only favourited emails | [optional] 
 **plus_address_id** | [**string**]()| Optional plus address ID filter | [optional] 

### Return type

[**PageEmailProjection**](PageEmailProjection)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **send_email_draft**
> SentEmailDto send_email_draft(draft_id => $draft_id)

Send an email draft

Send a saved draft using the existing inbox send pipeline. The draft is deleted only after the send succeeds.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $draft_id = null; # string | ID of draft

eval { 
    my $result = $api_instance->send_email_draft(draft_id => $draft_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->send_email_draft: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **draft_id** | [**string**]()| ID of draft | 

### Return type

[**SentEmailDto**](SentEmailDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **send_email_source_optional**
> send_email_source_optional(send_email_options => $send_email_options, inbox_id => $inbox_id, use_domain_pool => $use_domain_pool, virtual_send => $virtual_send)

Send email

Sends an email from an existing inbox, or creates a temporary inbox when `inboxId` is not provided. Supports `useDomainPool` and `virtualSend` inbox creation behavior for convenience sends.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $send_email_options = MailSlurp::Object::SendEmailOptions->new(); # SendEmailOptions | 
my $inbox_id = null; # string | ID of the inbox you want to send the email from
my $use_domain_pool = null; # boolean | Use domain pool. Optionally create inbox to send from using the mailslurp domain pool.
my $virtual_send = null; # boolean | Optionally create inbox to send from that is a virtual inbox and won't send to external addresses

eval { 
    $api_instance->send_email_source_optional(send_email_options => $send_email_options, inbox_id => $inbox_id, use_domain_pool => $use_domain_pool, virtual_send => $virtual_send);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->send_email_source_optional: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **send_email_options** | [**SendEmailOptions**](SendEmailOptions)|  | 
 **inbox_id** | [**string**]()| ID of the inbox you want to send the email from | [optional] 
 **use_domain_pool** | **boolean**| Use domain pool. Optionally create inbox to send from using the mailslurp domain pool. | [optional] 
 **virtual_send** | **boolean**| Optionally create inbox to send from that is a virtual inbox and won&#39;t send to external addresses | [optional] 

### Return type

void (empty response body)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **set_email_favourited**
> set_email_favourited(email_id => $email_id, favourited => $favourited)

Set email favourited state

Sets favourite state for an email for dashboard/search workflows.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | ID of email to set favourite state
my $favourited = null; # boolean | 

eval { 
    $api_instance->set_email_favourited(email_id => $email_id, favourited => $favourited);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->set_email_favourited: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()| ID of email to set favourite state | 
 **favourited** | **boolean**|  | 

### Return type

void (empty response body)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **update_email_draft**
> EmailDraftDto update_email_draft(draft_id => $draft_id, send_email_options => $send_email_options)

Update an email draft

Replace the SendEmailOptions stored for a draft. The draft remains attached to its original inbox; create a new draft to use a different inbox.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $draft_id = null; # string | ID of draft
my $send_email_options = MailSlurp::Object::SendEmailOptions->new(); # SendEmailOptions | 

eval { 
    my $result = $api_instance->update_email_draft(draft_id => $draft_id, send_email_options => $send_email_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->update_email_draft: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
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

# **validate_email**
> ValidationDto validate_email(email_id => $email_id)

Validate email HTML contents

Runs HTML validation on the email body when HTML is present. Non-HTML emails are treated as valid for this check.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailControllerApi;
my $api_instance = MailSlurp::EmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | ID of email

eval { 
    my $result = $api_instance->validate_email(email_id => $email_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailControllerApi->validate_email: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()| ID of email | 

### Return type

[**ValidationDto**](ValidationDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)


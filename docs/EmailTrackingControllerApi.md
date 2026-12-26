# MailSlurp::EmailTrackingControllerApi

## Load the API package
```perl
use MailSlurp::Object::EmailTrackingControllerApi;
```

All URIs are relative to *https://api.mailslurp.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_tracked_emails**](EmailTrackingControllerApi#create_tracked_emails) | **POST** /email-tracking/emails | Create tracked emails
[**delete_tracked_email**](EmailTrackingControllerApi#delete_tracked_email) | **DELETE** /email-tracking/emails/{id} | Delete a tracked email
[**get_tracked_email**](EmailTrackingControllerApi#get_tracked_email) | **GET** /email-tracking/emails/{id} | Get a tracked email
[**get_tracked_email_events**](EmailTrackingControllerApi#get_tracked_email_events) | **GET** /email-tracking/emails/{id}/events | List a tracked email&#39;s events
[**get_tracked_emails**](EmailTrackingControllerApi#get_tracked_emails) | **GET** /email-tracking/emails | List tracked emails
[**get_tracking_batch**](EmailTrackingControllerApi#get_tracking_batch) | **GET** /email-tracking/batches/{batchId} | Get a tracking batch
[**get_tracking_client_report**](EmailTrackingControllerApi#get_tracking_client_report) | **GET** /email-tracking/client-report | Get a campaign client report
[**get_tracking_events**](EmailTrackingControllerApi#get_tracking_events) | **GET** /email-tracking/events | List tracking events for the account
[**get_tracking_recipients**](EmailTrackingControllerApi#get_tracking_recipients) | **GET** /email-tracking/recipients | List recipients by engagement
[**get_tracking_summary**](EmailTrackingControllerApi#get_tracking_summary) | **GET** /email-tracking/summary | Summarize tracking engagement
[**get_tracking_usage**](EmailTrackingControllerApi#get_tracking_usage) | **GET** /email-tracking/usage | Get tracked email usage
[**set_tracking_spend_cap**](EmailTrackingControllerApi#set_tracking_spend_cap) | **PUT** /email-tracking/usage/cap | Set the tracking spend cap
[**update_tracked_email**](EmailTrackingControllerApi#update_tracked_email) | **PATCH** /email-tracking/emails/{id} | Update a tracked email


# **create_tracked_emails**
> CreateTrackedEmailsResult create_tracked_emails(create_tracked_emails_options => $create_tracked_emails_options)

Create tracked emails

Instrument email HTML for open and click tracking for each recipient. Returns the HTML to send, or a template and tokens, or tracking URLs only. MailSlurp does not send the email.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailTrackingControllerApi;
my $api_instance = MailSlurp::EmailTrackingControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $create_tracked_emails_options = MailSlurp::Object::CreateTrackedEmailsOptions->new(); # CreateTrackedEmailsOptions | 

eval { 
    my $result = $api_instance->create_tracked_emails(create_tracked_emails_options => $create_tracked_emails_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailTrackingControllerApi->create_tracked_emails: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_tracked_emails_options** | [**CreateTrackedEmailsOptions**](CreateTrackedEmailsOptions)|  | 

### Return type

[**CreateTrackedEmailsResult**](CreateTrackedEmailsResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **delete_tracked_email**
> delete_tracked_email(id => $id)

Delete a tracked email

Erase a tracked email and its events. Links in emails already delivered keep redirecting. Usage is not refunded.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailTrackingControllerApi;
my $api_instance = MailSlurp::EmailTrackingControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $id = null; # string | 

eval { 
    $api_instance->delete_tracked_email(id => $id);
};
if ($@) {
    warn "Exception when calling EmailTrackingControllerApi->delete_tracked_email: $@\n";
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

# **get_tracked_email**
> TrackedEmailDto get_tracked_email(id => $id)

Get a tracked email

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailTrackingControllerApi;
my $api_instance = MailSlurp::EmailTrackingControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $id = null; # string | 

eval { 
    my $result = $api_instance->get_tracked_email(id => $id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailTrackingControllerApi->get_tracked_email: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | [**string**]()|  | 

### Return type

[**TrackedEmailDto**](TrackedEmailDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_tracked_email_events**
> ARRAY[TrackingEventDto] get_tracked_email_events(id => $id, limit => $limit)

List a tracked email's events

Opens and clicks for one tracked email, newest first, with how each was classified.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailTrackingControllerApi;
my $api_instance = MailSlurp::EmailTrackingControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $id = null; # string | 
my $limit = 50; # int | Maximum events to return, up to 100

eval { 
    my $result = $api_instance->get_tracked_email_events(id => $id, limit => $limit);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailTrackingControllerApi->get_tracked_email_events: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | [**string**]()|  | 
 **limit** | **int**| Maximum events to return, up to 100 | [optional] [default to 50]

### Return type

[**ARRAY[TrackingEventDto]**](TrackingEventDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_tracked_emails**
> PageTrackedEmail get_tracked_emails(campaign => $campaign, tag => $tag, recipient => $recipient, external_id => $external_id, batch_id => $batch_id, inbox_id => $inbox_id, state => $state, since => $since, before => $before, page => $page, size => $size, sort => $sort)

List tracked emails

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailTrackingControllerApi;
my $api_instance = MailSlurp::EmailTrackingControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $campaign = "campaign_example"; # string | Optional campaign filter
my $tag = [("null")]; # ARRAY[string] | Optional tag filter; repeat to require every tag
my $recipient = "recipient_example"; # string | Optional recipient email filter
my $external_id = "external_id_example"; # string | Optional external id filter
my $batch_id = null; # string | Optional batch filter
my $inbox_id = null; # string | Optional sending inbox filter
my $state = "state_example"; # string | Optional engagement state filter
my $since = DateTime->from_epoch(epoch => str2time('null')); # DateTime | Filter by created at after the given timestamp
my $before = DateTime->from_epoch(epoch => str2time('null')); # DateTime | Filter by created at before the given timestamp
my $page = 0; # int | Optional page index
my $size = 20; # int | Optional page size
my $sort = 'DESC'; # string | Optional createdAt sort direction ASC or DESC

eval { 
    my $result = $api_instance->get_tracked_emails(campaign => $campaign, tag => $tag, recipient => $recipient, external_id => $external_id, batch_id => $batch_id, inbox_id => $inbox_id, state => $state, since => $since, before => $before, page => $page, size => $size, sort => $sort);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailTrackingControllerApi->get_tracked_emails: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **campaign** | **string**| Optional campaign filter | [optional] 
 **tag** | [**ARRAY[string]**](string)| Optional tag filter; repeat to require every tag | [optional] 
 **recipient** | **string**| Optional recipient email filter | [optional] 
 **external_id** | **string**| Optional external id filter | [optional] 
 **batch_id** | [**string**]()| Optional batch filter | [optional] 
 **inbox_id** | [**string**]()| Optional sending inbox filter | [optional] 
 **state** | **string**| Optional engagement state filter | [optional] 
 **since** | **DateTime**| Filter by created at after the given timestamp | [optional] 
 **before** | **DateTime**| Filter by created at before the given timestamp | [optional] 
 **page** | **int**| Optional page index | [optional] [default to 0]
 **size** | **int**| Optional page size | [optional] [default to 20]
 **sort** | **string**| Optional createdAt sort direction ASC or DESC | [optional] [default to &#39;DESC&#39;]

### Return type

[**PageTrackedEmail**](PageTrackedEmail)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_tracking_batch**
> TrackingBatchDto get_tracking_batch(batch_id => $batch_id)

Get a tracking batch

The links, template and engagement counts of one create call.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailTrackingControllerApi;
my $api_instance = MailSlurp::EmailTrackingControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $batch_id = null; # string | 

eval { 
    my $result = $api_instance->get_tracking_batch(batch_id => $batch_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailTrackingControllerApi->get_tracking_batch: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **batch_id** | [**string**]()|  | 

### Return type

[**TrackingBatchDto**](TrackingBatchDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_tracking_client_report**
> TrackingClientReportDto get_tracking_client_report(campaign => $campaign, since => $since, before => $before)

Get a campaign client report

Count image fetch and click device signals on up to 5,000 tracked messages created in a campaign. Counts are per message and can overlap. Defaults to the last 30 days. Image proxy signals leave the device unknown.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailTrackingControllerApi;
my $api_instance = MailSlurp::EmailTrackingControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $campaign = "campaign_example"; # string | 
my $since = DateTime->from_epoch(epoch => str2time('null')); # DateTime | 
my $before = DateTime->from_epoch(epoch => str2time('null')); # DateTime | 

eval { 
    my $result = $api_instance->get_tracking_client_report(campaign => $campaign, since => $since, before => $before);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailTrackingControllerApi->get_tracking_client_report: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **campaign** | **string**|  | 
 **since** | **DateTime**|  | [optional] 
 **before** | **DateTime**|  | [optional] 

### Return type

[**TrackingClientReportDto**](TrackingClientReportDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_tracking_events**
> TrackingEventFeedDto get_tracking_events(cursor => $cursor, since => $since, limit => $limit, type => $type, human_only => $human_only)

List tracking events for the account

Opens and clicks across all tracked emails in time order. Persist nextCursor and pass it back to read only new events; the polling alternative to webhooks.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailTrackingControllerApi;
my $api_instance = MailSlurp::EmailTrackingControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $cursor = "cursor_example"; # string | Cursor from the previous call
my $since = DateTime->from_epoch(epoch => str2time('null')); # DateTime | Where to start without a cursor; default 24 hours ago, at most 30 days
my $limit = 100; # int | Maximum events, up to 200
my $type = [("null")]; # ARRAY[string] | OPEN or CLICK; repeat for both
my $human_only = false; # boolean | Only events that look like a person

eval { 
    my $result = $api_instance->get_tracking_events(cursor => $cursor, since => $since, limit => $limit, type => $type, human_only => $human_only);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailTrackingControllerApi->get_tracking_events: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **cursor** | **string**| Cursor from the previous call | [optional] 
 **since** | **DateTime**| Where to start without a cursor; default 24 hours ago, at most 30 days | [optional] 
 **limit** | **int**| Maximum events, up to 200 | [optional] [default to 100]
 **type** | [**ARRAY[string]**](string)| OPEN or CLICK; repeat for both | [optional] 
 **human_only** | **boolean**| Only events that look like a person | [optional] [default to false]

### Return type

[**TrackingEventFeedDto**](TrackingEventFeedDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_tracking_recipients**
> PageTrackedEmail get_tracking_recipients(state => $state, not_state => $not_state, campaign => $campaign, tag => $tag, batch_id => $batch_id, since => $since, before => $before, page => $page, size => $size, sort => $sort)

List recipients by engagement

Recipients who reached at least `state` and have not reached `notState`. For example state=CLICKED&notState=REPLIED lists people to follow up with.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailTrackingControllerApi;
my $api_instance = MailSlurp::EmailTrackingControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $state = "state_example"; # string | Minimum stage reached
my $not_state = "not_state_example"; # string | Stage not yet reached
my $campaign = "campaign_example"; # string | 
my $tag = [("null")]; # ARRAY[string] | 
my $batch_id = null; # string | 
my $since = DateTime->from_epoch(epoch => str2time('null')); # DateTime | 
my $before = DateTime->from_epoch(epoch => str2time('null')); # DateTime | 
my $page = 0; # int | 
my $size = 20; # int | 
my $sort = 'DESC'; # string | 

eval { 
    my $result = $api_instance->get_tracking_recipients(state => $state, not_state => $not_state, campaign => $campaign, tag => $tag, batch_id => $batch_id, since => $since, before => $before, page => $page, size => $size, sort => $sort);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailTrackingControllerApi->get_tracking_recipients: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **state** | **string**| Minimum stage reached | [optional] 
 **not_state** | **string**| Stage not yet reached | [optional] 
 **campaign** | **string**|  | [optional] 
 **tag** | [**ARRAY[string]**](string)|  | [optional] 
 **batch_id** | [**string**]()|  | [optional] 
 **since** | **DateTime**|  | [optional] 
 **before** | **DateTime**|  | [optional] 
 **page** | **int**|  | [optional] [default to 0]
 **size** | **int**|  | [optional] [default to 20]
 **sort** | **string**|  | [optional] [default to &#39;DESC&#39;]

### Return type

[**PageTrackedEmail**](PageTrackedEmail)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_tracking_summary**
> TrackingSummaryDto get_tracking_summary(group_by => $group_by, campaign => $campaign, tag => $tag, batch_id => $batch_id, since => $since, before => $before)

Summarize tracking engagement

Tracked, opened, clicked and replied counts and rates, grouped by campaign, tag, batch or day.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailTrackingControllerApi;
my $api_instance = MailSlurp::EmailTrackingControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $group_by = 'CAMPAIGN'; # string | 
my $campaign = "campaign_example"; # string | 
my $tag = "tag_example"; # string | 
my $batch_id = null; # string | 
my $since = DateTime->from_epoch(epoch => str2time('null')); # DateTime | 
my $before = DateTime->from_epoch(epoch => str2time('null')); # DateTime | 

eval { 
    my $result = $api_instance->get_tracking_summary(group_by => $group_by, campaign => $campaign, tag => $tag, batch_id => $batch_id, since => $since, before => $before);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailTrackingControllerApi->get_tracking_summary: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **group_by** | **string**|  | [optional] [default to &#39;CAMPAIGN&#39;]
 **campaign** | **string**|  | [optional] 
 **tag** | **string**|  | [optional] 
 **batch_id** | [**string**]()|  | [optional] 
 **since** | **DateTime**|  | [optional] 
 **before** | **DateTime**|  | [optional] 

### Return type

[**TrackingSummaryDto**](TrackingSummaryDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_tracking_usage**
> EmailTrackingUsageDto get_tracking_usage()

Get tracked email usage

Tracked emails included in this billing period, how many are used and how many remain. Call it before a large batch.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailTrackingControllerApi;
my $api_instance = MailSlurp::EmailTrackingControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);


eval { 
    my $result = $api_instance->get_tracking_usage();
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailTrackingControllerApi->get_tracking_usage: $@\n";
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**EmailTrackingUsageDto**](EmailTrackingUsageDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **set_tracking_spend_cap**
> EmailTrackingUsageDto set_tracking_spend_cap(set_tracking_spend_cap_options => $set_tracking_spend_cap_options)

Set the tracking spend cap

Set or clear the account's monthly maximum number of tracked emails, including the allowance. A call that would pass it is refused with W_426_TRACKING_SPEND_CAP_REACHED. Needs an account admin or the MANAGE_BILLING permission.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailTrackingControllerApi;
my $api_instance = MailSlurp::EmailTrackingControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $set_tracking_spend_cap_options = MailSlurp::Object::SetTrackingSpendCapOptions->new(); # SetTrackingSpendCapOptions | 

eval { 
    my $result = $api_instance->set_tracking_spend_cap(set_tracking_spend_cap_options => $set_tracking_spend_cap_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailTrackingControllerApi->set_tracking_spend_cap: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **set_tracking_spend_cap_options** | [**SetTrackingSpendCapOptions**](SetTrackingSpendCapOptions)|  | 

### Return type

[**EmailTrackingUsageDto**](EmailTrackingUsageDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **update_tracked_email**
> TrackedEmailDto update_tracked_email(id => $id, update_tracked_email_options => $update_tracked_email_options)

Update a tracked email

Change tags, metadata or campaign, or stop recording events. Links keep redirecting.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailTrackingControllerApi;
my $api_instance = MailSlurp::EmailTrackingControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $id = null; # string | 
my $update_tracked_email_options = MailSlurp::Object::UpdateTrackedEmailOptions->new(); # UpdateTrackedEmailOptions | 

eval { 
    my $result = $api_instance->update_tracked_email(id => $id, update_tracked_email_options => $update_tracked_email_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailTrackingControllerApi->update_tracked_email: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | [**string**]()|  | 
 **update_tracked_email_options** | [**UpdateTrackedEmailOptions**](UpdateTrackedEmailOptions)|  | 

### Return type

[**TrackedEmailDto**](TrackedEmailDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)


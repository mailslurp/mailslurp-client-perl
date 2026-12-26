# MailSlurp::ApiInboxPlacementTestControllerApi

## Load the API package
```perl
use MailSlurp::Object::ApiInboxPlacementTestControllerApi;
```

All URIs are relative to *https://api.mailslurp.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**confirm_inbox_placement_test_sent**](ApiInboxPlacementTestControllerApi#confirm_inbox_placement_test_sent) | **POST** /inbox-placement-tests/{id}/confirm-sent | Confirm an inbox placement test email has been sent
[**create_inbox_placement_test**](ApiInboxPlacementTestControllerApi#create_inbox_placement_test) | **POST** /inbox-placement-tests | Create a new direct-send inbox placement test
[**export_inbox_placement_seed_list**](ApiInboxPlacementTestControllerApi#export_inbox_placement_seed_list) | **GET** /inbox-placement-tests/{id}/seed-list.csv | Download inbox placement seed addresses as an email-platform CSV
[**export_inbox_placement_test_results**](ApiInboxPlacementTestControllerApi#export_inbox_placement_test_results) | **GET** /inbox-placement-tests/{id}/results/export | Export inbox placement test results as CSV
[**get_inbox_placement_analytics_breakdown**](ApiInboxPlacementTestControllerApi#get_inbox_placement_analytics_breakdown) | **GET** /inbox-placement-tests/analytics/breakdown | Get inbox placement analytics breakdowns
[**get_inbox_placement_analytics_series**](ApiInboxPlacementTestControllerApi#get_inbox_placement_analytics_series) | **GET** /inbox-placement-tests/analytics/series | Get inbox placement analytics time series
[**get_inbox_placement_public_share**](ApiInboxPlacementTestControllerApi#get_inbox_placement_public_share) | **GET** /inbox-placement-tests/share/{shareToken} | Get a public inbox placement share
[**get_inbox_placement_public_share_analysis**](ApiInboxPlacementTestControllerApi#get_inbox_placement_public_share_analysis) | **GET** /inbox-placement-tests/share/{shareToken}/analysis | Get public inbox placement share analysis
[**get_inbox_placement_test**](ApiInboxPlacementTestControllerApi#get_inbox_placement_test) | **GET** /inbox-placement-tests/{id} | Get inbox placement test run
[**get_inbox_placement_test_analysis**](ApiInboxPlacementTestControllerApi#get_inbox_placement_test_analysis) | **GET** /inbox-placement-tests/{id}/analysis | Get inbox placement run analysis
[**get_inbox_placement_test_results**](ApiInboxPlacementTestControllerApi#get_inbox_placement_test_results) | **GET** /inbox-placement-tests/{id}/results | Get inbox placement test results
[**get_inbox_placement_tests**](ApiInboxPlacementTestControllerApi#get_inbox_placement_tests) | **GET** /inbox-placement-tests | List inbox placement test runs
[**prepare_inbox_placement_test**](ApiInboxPlacementTestControllerApi#prepare_inbox_placement_test) | **POST** /inbox-placement-tests/prepare | Prepare a direct-send inbox placement test without consuming allowance


# **confirm_inbox_placement_test_sent**
> InboxPlacementTestRunDto confirm_inbox_placement_test_sent(id => $id)

Confirm an inbox placement test email has been sent

Reconcile any messages that arrived after seed reservation, commit allowance, and move a prepared dashboard test into its active lifecycle. This operation is idempotent.

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiInboxPlacementTestControllerApi;
my $api_instance = MailSlurp::ApiInboxPlacementTestControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $id = null; # string | 

eval { 
    my $result = $api_instance->confirm_inbox_placement_test_sent(id => $id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiInboxPlacementTestControllerApi->confirm_inbox_placement_test_sent: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | [**string**]()|  | 

### Return type

[**InboxPlacementTestRunDto**](InboxPlacementTestRunDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **create_inbox_placement_test**
> InboxPlacementTestRunDto create_inbox_placement_test(create_inbox_placement_test_options => $create_inbox_placement_test_options)

Create a new direct-send inbox placement test

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiInboxPlacementTestControllerApi;
my $api_instance = MailSlurp::ApiInboxPlacementTestControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $create_inbox_placement_test_options = MailSlurp::Object::CreateInboxPlacementTestOptions->new(); # CreateInboxPlacementTestOptions | 

eval { 
    my $result = $api_instance->create_inbox_placement_test(create_inbox_placement_test_options => $create_inbox_placement_test_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiInboxPlacementTestControllerApi->create_inbox_placement_test: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_inbox_placement_test_options** | [**CreateInboxPlacementTestOptions**](CreateInboxPlacementTestOptions)|  | 

### Return type

[**InboxPlacementTestRunDto**](InboxPlacementTestRunDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **export_inbox_placement_seed_list**
> export_inbox_placement_seed_list(id => $id, provider => $provider)

Download inbox placement seed addresses as an email-platform CSV

Export the current run's seed addresses with headers recognized by the selected email platform. Downloading a prepared seed list does not confirm the send or consume allowance.

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiInboxPlacementTestControllerApi;
my $api_instance = MailSlurp::ApiInboxPlacementTestControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $id = null; # string | 
my $provider = 'GENERIC'; # string | 

eval { 
    $api_instance->export_inbox_placement_seed_list(id => $id, provider => $provider);
};
if ($@) {
    warn "Exception when calling ApiInboxPlacementTestControllerApi->export_inbox_placement_seed_list: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | [**string**]()|  | 
 **provider** | **string**|  | [optional] [default to &#39;GENERIC&#39;]

### Return type

void (empty response body)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **export_inbox_placement_test_results**
> export_inbox_placement_test_results(id => $id)

Export inbox placement test results as CSV

Export one row per placement target, including run-level delivery totals, 0-10 placement scores, and target placement outcome fields.

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiInboxPlacementTestControllerApi;
my $api_instance = MailSlurp::ApiInboxPlacementTestControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $id = null; # string | 

eval { 
    $api_instance->export_inbox_placement_test_results(id => $id);
};
if ($@) {
    warn "Exception when calling ApiInboxPlacementTestControllerApi->export_inbox_placement_test_results: $@\n";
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

# **get_inbox_placement_analytics_breakdown**
> InboxPlacementAnalyticsBreakdownDto get_inbox_placement_analytics_breakdown(since => $since, before => $before, sender_domain => $sender_domain, from_email => $from_email, limit => $limit)

Get inbox placement analytics breakdowns

Return aggregated folder, provider, sender-domain, and from-email breakdowns for inbox placement runs in a time range.

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiInboxPlacementTestControllerApi;
my $api_instance = MailSlurp::ApiInboxPlacementTestControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $since = DateTime->from_epoch(epoch => str2time('null')); # DateTime | 
my $before = DateTime->from_epoch(epoch => str2time('null')); # DateTime | 
my $sender_domain = "sender_domain_example"; # string | 
my $from_email = "from_email_example"; # string | 
my $limit = 56; # int | 

eval { 
    my $result = $api_instance->get_inbox_placement_analytics_breakdown(since => $since, before => $before, sender_domain => $sender_domain, from_email => $from_email, limit => $limit);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiInboxPlacementTestControllerApi->get_inbox_placement_analytics_breakdown: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **since** | **DateTime**|  | [optional] 
 **before** | **DateTime**|  | [optional] 
 **sender_domain** | **string**|  | [optional] 
 **from_email** | **string**|  | [optional] 
 **limit** | **int**|  | [optional] 

### Return type

[**InboxPlacementAnalyticsBreakdownDto**](InboxPlacementAnalyticsBreakdownDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_inbox_placement_analytics_series**
> InboxPlacementAnalyticsSeriesDto get_inbox_placement_analytics_series(since => $since, before => $before, bucket => $bucket, group_by => $group_by, sender_domain => $sender_domain, from_email => $from_email, run_limit => $run_limit, group_limit => $group_limit)

Get inbox placement analytics time series

Return chart-ready inbox placement metrics over time, with optional sender/domain filters and grouped comparisons for sender domains or from-email addresses.

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiInboxPlacementTestControllerApi;
my $api_instance = MailSlurp::ApiInboxPlacementTestControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $since = DateTime->from_epoch(epoch => str2time('null')); # DateTime | 
my $before = DateTime->from_epoch(epoch => str2time('null')); # DateTime | 
my $bucket = 'DAY'; # string | 
my $group_by = 'NONE'; # string | 
my $sender_domain = "sender_domain_example"; # string | 
my $from_email = "from_email_example"; # string | 
my $run_limit = 56; # int | 
my $group_limit = 56; # int | 

eval { 
    my $result = $api_instance->get_inbox_placement_analytics_series(since => $since, before => $before, bucket => $bucket, group_by => $group_by, sender_domain => $sender_domain, from_email => $from_email, run_limit => $run_limit, group_limit => $group_limit);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiInboxPlacementTestControllerApi->get_inbox_placement_analytics_series: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **since** | **DateTime**|  | [optional] 
 **before** | **DateTime**|  | [optional] 
 **bucket** | **string**|  | [optional] [default to &#39;DAY&#39;]
 **group_by** | **string**|  | [optional] [default to &#39;NONE&#39;]
 **sender_domain** | **string**|  | [optional] 
 **from_email** | **string**|  | [optional] 
 **run_limit** | **int**|  | [optional] 
 **group_limit** | **int**|  | [optional] 

### Return type

[**InboxPlacementAnalyticsSeriesDto**](InboxPlacementAnalyticsSeriesDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_inbox_placement_public_share**
> InboxPlacementPublicShareDto get_inbox_placement_public_share(share_token => $share_token)

Get a public inbox placement share

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiInboxPlacementTestControllerApi;
my $api_instance = MailSlurp::ApiInboxPlacementTestControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $share_token = "share_token_example"; # string | 

eval { 
    my $result = $api_instance->get_inbox_placement_public_share(share_token => $share_token);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiInboxPlacementTestControllerApi->get_inbox_placement_public_share: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **share_token** | **string**|  | 

### Return type

[**InboxPlacementPublicShareDto**](InboxPlacementPublicShareDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_inbox_placement_public_share_analysis**
> InboxPlacementAnalysisBundleDto get_inbox_placement_public_share_analysis(share_token => $share_token)

Get public inbox placement share analysis

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiInboxPlacementTestControllerApi;
my $api_instance = MailSlurp::ApiInboxPlacementTestControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $share_token = "share_token_example"; # string | 

eval { 
    my $result = $api_instance->get_inbox_placement_public_share_analysis(share_token => $share_token);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiInboxPlacementTestControllerApi->get_inbox_placement_public_share_analysis: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **share_token** | **string**|  | 

### Return type

[**InboxPlacementAnalysisBundleDto**](InboxPlacementAnalysisBundleDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_inbox_placement_test**
> InboxPlacementTestRunDto get_inbox_placement_test(id => $id)

Get inbox placement test run

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiInboxPlacementTestControllerApi;
my $api_instance = MailSlurp::ApiInboxPlacementTestControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $id = null; # string | 

eval { 
    my $result = $api_instance->get_inbox_placement_test(id => $id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiInboxPlacementTestControllerApi->get_inbox_placement_test: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | [**string**]()|  | 

### Return type

[**InboxPlacementTestRunDto**](InboxPlacementTestRunDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_inbox_placement_test_analysis**
> InboxPlacementAnalysisBundleDto get_inbox_placement_test_analysis(id => $id)

Get inbox placement run analysis

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiInboxPlacementTestControllerApi;
my $api_instance = MailSlurp::ApiInboxPlacementTestControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $id = null; # string | 

eval { 
    my $result = $api_instance->get_inbox_placement_test_analysis(id => $id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiInboxPlacementTestControllerApi->get_inbox_placement_test_analysis: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | [**string**]()|  | 

### Return type

[**InboxPlacementAnalysisBundleDto**](InboxPlacementAnalysisBundleDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_inbox_placement_test_results**
> InboxPlacementTestResultsDto get_inbox_placement_test_results(id => $id)

Get inbox placement test results

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiInboxPlacementTestControllerApi;
my $api_instance = MailSlurp::ApiInboxPlacementTestControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $id = null; # string | 

eval { 
    my $result = $api_instance->get_inbox_placement_test_results(id => $id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiInboxPlacementTestControllerApi->get_inbox_placement_test_results: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | [**string**]()|  | 

### Return type

[**InboxPlacementTestResultsDto**](InboxPlacementTestResultsDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_inbox_placement_tests**
> ARRAY[InboxPlacementTestRunDto] get_inbox_placement_tests(limit => $limit)

List inbox placement test runs

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiInboxPlacementTestControllerApi;
my $api_instance = MailSlurp::ApiInboxPlacementTestControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $limit = 50; # int | 

eval { 
    my $result = $api_instance->get_inbox_placement_tests(limit => $limit);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiInboxPlacementTestControllerApi->get_inbox_placement_tests: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **int**|  | [optional] [default to 50]

### Return type

[**ARRAY[InboxPlacementTestRunDto]**](InboxPlacementTestRunDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **prepare_inbox_placement_test**
> InboxPlacementTestRunDto prepare_inbox_placement_test(create_inbox_placement_test_options => $create_inbox_placement_test_options)

Prepare a direct-send inbox placement test without consuming allowance

Reserve seed addresses for the dashboard create flow. The run remains staged and allowance is not committed until send confirmation. Reuses a recent active preparation when possible.

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiInboxPlacementTestControllerApi;
my $api_instance = MailSlurp::ApiInboxPlacementTestControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $create_inbox_placement_test_options = MailSlurp::Object::CreateInboxPlacementTestOptions->new(); # CreateInboxPlacementTestOptions | 

eval { 
    my $result = $api_instance->prepare_inbox_placement_test(create_inbox_placement_test_options => $create_inbox_placement_test_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiInboxPlacementTestControllerApi->prepare_inbox_placement_test: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_inbox_placement_test_options** | [**CreateInboxPlacementTestOptions**](CreateInboxPlacementTestOptions)|  | 

### Return type

[**InboxPlacementTestRunDto**](InboxPlacementTestRunDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)


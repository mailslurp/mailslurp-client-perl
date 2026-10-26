# MailSlurp::DomainMonitorControllerApi

## Load the API package
```perl
use MailSlurp::Object::DomainMonitorControllerApi;
```

All URIs are relative to *https://api.mailslurp.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**compare_domain_monitor_runs**](DomainMonitorControllerApi#compare_domain_monitor_runs) | **GET** /domain-monitor/monitors/{monitorId}/runs/{runId}/compare/{otherRunId} | Compare two monitor runs
[**create_domain_monitor**](DomainMonitorControllerApi#create_domain_monitor) | **POST** /domain-monitor/monitors | Create domain monitor
[**create_domain_monitor_alert_sink**](DomainMonitorControllerApi#create_domain_monitor_alert_sink) | **POST** /domain-monitor/monitors/{monitorId}/alert-sinks | Create alert sink for monitor
[**create_domain_monitor_email_verification_address**](DomainMonitorControllerApi#create_domain_monitor_email_verification_address) | **POST** /domain-monitor/monitors/{monitorId}/email-verification-address | Create or rotate domain monitor email verification address
[**delete_domain_monitor**](DomainMonitorControllerApi#delete_domain_monitor) | **DELETE** /domain-monitor/monitors/{monitorId} | Delete domain monitor
[**delete_domain_monitor_alert_sink**](DomainMonitorControllerApi#delete_domain_monitor_alert_sink) | **DELETE** /domain-monitor/monitors/{monitorId}/alert-sinks/{sinkId} | Delete monitor alert sink
[**delete_domain_monitor_observed_auth_sample**](DomainMonitorControllerApi#delete_domain_monitor_observed_auth_sample) | **DELETE** /domain-monitor/monitors/{monitorId}/observed-auth-samples/{sampleId} | Delete domain monitor observed authentication sample
[**export_domain_monitor_run_results**](DomainMonitorControllerApi#export_domain_monitor_run_results) | **GET** /domain-monitor/monitors/{monitorId}/runs/{runId}/results/export | Export monitor run results as CSV
[**get_domain_monitor**](DomainMonitorControllerApi#get_domain_monitor) | **GET** /domain-monitor/monitors/{monitorId} | Get domain monitor
[**get_domain_monitor_alert_sinks**](DomainMonitorControllerApi#get_domain_monitor_alert_sinks) | **GET** /domain-monitor/monitors/{monitorId}/alert-sinks | List alert sinks for monitor
[**get_domain_monitor_auth_stack**](DomainMonitorControllerApi#get_domain_monitor_auth_stack) | **GET** /domain-monitor/monitors/{monitorId}/auth-stack | Get current auth stack for monitor domain
[**get_domain_monitor_email_verification**](DomainMonitorControllerApi#get_domain_monitor_email_verification) | **GET** /domain-monitor/monitors/{monitorId}/email-verification | Get domain monitor email verification setup
[**get_domain_monitor_insights**](DomainMonitorControllerApi#get_domain_monitor_insights) | **GET** /domain-monitor/monitors/{monitorId}/insights | Get monitor insights
[**get_domain_monitor_observed_auth_samples**](DomainMonitorControllerApi#get_domain_monitor_observed_auth_samples) | **GET** /domain-monitor/monitors/{monitorId}/observed-auth-samples | List domain monitor observed authentication samples
[**get_domain_monitor_run**](DomainMonitorControllerApi#get_domain_monitor_run) | **GET** /domain-monitor/monitors/{monitorId}/runs/{runId} | Get monitor run
[**get_domain_monitor_runs**](DomainMonitorControllerApi#get_domain_monitor_runs) | **GET** /domain-monitor/monitors/{monitorId}/runs | List monitor runs
[**get_domain_monitor_series**](DomainMonitorControllerApi#get_domain_monitor_series) | **GET** /domain-monitor/monitors/{monitorId}/series | Get monitor trend series
[**get_domain_monitor_summary**](DomainMonitorControllerApi#get_domain_monitor_summary) | **GET** /domain-monitor/monitors/{monitorId}/summary | Get domain monitor summary
[**get_domain_monitors**](DomainMonitorControllerApi#get_domain_monitors) | **GET** /domain-monitor/monitors | List domain monitors
[**run_domain_monitor_now**](DomainMonitorControllerApi#run_domain_monitor_now) | **POST** /domain-monitor/monitors/{monitorId}/run-now | Run monitor now
[**run_due_domain_monitors**](DomainMonitorControllerApi#run_due_domain_monitors) | **POST** /domain-monitor/monitors/run-due | Run due monitors for user
[**update_domain_monitor**](DomainMonitorControllerApi#update_domain_monitor) | **PUT** /domain-monitor/monitors/{monitorId} | Update domain monitor


# **compare_domain_monitor_runs**
> DomainMonitorRunComparisonDto compare_domain_monitor_runs(monitor_id => $monitor_id, run_id => $run_id, other_run_id => $other_run_id)

Compare two monitor runs

### Example 
```perl
use Data::Dumper;
use MailSlurp::DomainMonitorControllerApi;
my $api_instance = MailSlurp::DomainMonitorControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $monitor_id = null; # string | 
my $run_id = null; # string | 
my $other_run_id = null; # string | 

eval { 
    my $result = $api_instance->compare_domain_monitor_runs(monitor_id => $monitor_id, run_id => $run_id, other_run_id => $other_run_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DomainMonitorControllerApi->compare_domain_monitor_runs: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **monitor_id** | [**string**]()|  | 
 **run_id** | [**string**]()|  | 
 **other_run_id** | [**string**]()|  | 

### Return type

[**DomainMonitorRunComparisonDto**](DomainMonitorRunComparisonDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **create_domain_monitor**
> DomainMonitorDto create_domain_monitor(create_domain_monitor_options => $create_domain_monitor_options)

Create domain monitor

### Example 
```perl
use Data::Dumper;
use MailSlurp::DomainMonitorControllerApi;
my $api_instance = MailSlurp::DomainMonitorControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $create_domain_monitor_options = MailSlurp::Object::CreateDomainMonitorOptions->new(); # CreateDomainMonitorOptions | 

eval { 
    my $result = $api_instance->create_domain_monitor(create_domain_monitor_options => $create_domain_monitor_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DomainMonitorControllerApi->create_domain_monitor: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_domain_monitor_options** | [**CreateDomainMonitorOptions**](CreateDomainMonitorOptions)|  | 

### Return type

[**DomainMonitorDto**](DomainMonitorDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **create_domain_monitor_alert_sink**
> DomainMonitorAlertSinkDto create_domain_monitor_alert_sink(monitor_id => $monitor_id, create_domain_monitor_alert_sink_options => $create_domain_monitor_alert_sink_options)

Create alert sink for monitor

### Example 
```perl
use Data::Dumper;
use MailSlurp::DomainMonitorControllerApi;
my $api_instance = MailSlurp::DomainMonitorControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $monitor_id = null; # string | 
my $create_domain_monitor_alert_sink_options = MailSlurp::Object::CreateDomainMonitorAlertSinkOptions->new(); # CreateDomainMonitorAlertSinkOptions | 

eval { 
    my $result = $api_instance->create_domain_monitor_alert_sink(monitor_id => $monitor_id, create_domain_monitor_alert_sink_options => $create_domain_monitor_alert_sink_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DomainMonitorControllerApi->create_domain_monitor_alert_sink: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **monitor_id** | [**string**]()|  | 
 **create_domain_monitor_alert_sink_options** | [**CreateDomainMonitorAlertSinkOptions**](CreateDomainMonitorAlertSinkOptions)|  | 

### Return type

[**DomainMonitorAlertSinkDto**](DomainMonitorAlertSinkDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **create_domain_monitor_email_verification_address**
> DomainMonitorEmailVerificationDto create_domain_monitor_email_verification_address(monitor_id => $monitor_id)

Create or rotate domain monitor email verification address

### Example 
```perl
use Data::Dumper;
use MailSlurp::DomainMonitorControllerApi;
my $api_instance = MailSlurp::DomainMonitorControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $monitor_id = null; # string | 

eval { 
    my $result = $api_instance->create_domain_monitor_email_verification_address(monitor_id => $monitor_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DomainMonitorControllerApi->create_domain_monitor_email_verification_address: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **monitor_id** | [**string**]()|  | 

### Return type

[**DomainMonitorEmailVerificationDto**](DomainMonitorEmailVerificationDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **delete_domain_monitor**
> delete_domain_monitor(monitor_id => $monitor_id)

Delete domain monitor

### Example 
```perl
use Data::Dumper;
use MailSlurp::DomainMonitorControllerApi;
my $api_instance = MailSlurp::DomainMonitorControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $monitor_id = null; # string | 

eval { 
    $api_instance->delete_domain_monitor(monitor_id => $monitor_id);
};
if ($@) {
    warn "Exception when calling DomainMonitorControllerApi->delete_domain_monitor: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **monitor_id** | [**string**]()|  | 

### Return type

void (empty response body)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **delete_domain_monitor_alert_sink**
> delete_domain_monitor_alert_sink(monitor_id => $monitor_id, sink_id => $sink_id)

Delete monitor alert sink

### Example 
```perl
use Data::Dumper;
use MailSlurp::DomainMonitorControllerApi;
my $api_instance = MailSlurp::DomainMonitorControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $monitor_id = null; # string | 
my $sink_id = null; # string | 

eval { 
    $api_instance->delete_domain_monitor_alert_sink(monitor_id => $monitor_id, sink_id => $sink_id);
};
if ($@) {
    warn "Exception when calling DomainMonitorControllerApi->delete_domain_monitor_alert_sink: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **monitor_id** | [**string**]()|  | 
 **sink_id** | [**string**]()|  | 

### Return type

void (empty response body)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **delete_domain_monitor_observed_auth_sample**
> delete_domain_monitor_observed_auth_sample(monitor_id => $monitor_id, sample_id => $sample_id)

Delete domain monitor observed authentication sample

### Example 
```perl
use Data::Dumper;
use MailSlurp::DomainMonitorControllerApi;
my $api_instance = MailSlurp::DomainMonitorControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $monitor_id = null; # string | 
my $sample_id = null; # string | 

eval { 
    $api_instance->delete_domain_monitor_observed_auth_sample(monitor_id => $monitor_id, sample_id => $sample_id);
};
if ($@) {
    warn "Exception when calling DomainMonitorControllerApi->delete_domain_monitor_observed_auth_sample: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **monitor_id** | [**string**]()|  | 
 **sample_id** | [**string**]()|  | 

### Return type

void (empty response body)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **export_domain_monitor_run_results**
> export_domain_monitor_run_results(monitor_id => $monitor_id, run_id => $run_id)

Export monitor run results as CSV

Export one row per domain monitor check, including run-level score metadata and per-check pass, fail, or not-checked status.

### Example 
```perl
use Data::Dumper;
use MailSlurp::DomainMonitorControllerApi;
my $api_instance = MailSlurp::DomainMonitorControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $monitor_id = null; # string | 
my $run_id = null; # string | 

eval { 
    $api_instance->export_domain_monitor_run_results(monitor_id => $monitor_id, run_id => $run_id);
};
if ($@) {
    warn "Exception when calling DomainMonitorControllerApi->export_domain_monitor_run_results: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **monitor_id** | [**string**]()|  | 
 **run_id** | [**string**]()|  | 

### Return type

void (empty response body)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_domain_monitor**
> DomainMonitorDto get_domain_monitor(monitor_id => $monitor_id)

Get domain monitor

### Example 
```perl
use Data::Dumper;
use MailSlurp::DomainMonitorControllerApi;
my $api_instance = MailSlurp::DomainMonitorControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $monitor_id = null; # string | 

eval { 
    my $result = $api_instance->get_domain_monitor(monitor_id => $monitor_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DomainMonitorControllerApi->get_domain_monitor: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **monitor_id** | [**string**]()|  | 

### Return type

[**DomainMonitorDto**](DomainMonitorDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_domain_monitor_alert_sinks**
> ARRAY[DomainMonitorAlertSinkDto] get_domain_monitor_alert_sinks(monitor_id => $monitor_id)

List alert sinks for monitor

### Example 
```perl
use Data::Dumper;
use MailSlurp::DomainMonitorControllerApi;
my $api_instance = MailSlurp::DomainMonitorControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $monitor_id = null; # string | 

eval { 
    my $result = $api_instance->get_domain_monitor_alert_sinks(monitor_id => $monitor_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DomainMonitorControllerApi->get_domain_monitor_alert_sinks: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **monitor_id** | [**string**]()|  | 

### Return type

[**ARRAY[DomainMonitorAlertSinkDto]**](DomainMonitorAlertSinkDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_domain_monitor_auth_stack**
> CheckEmailAuthStackResults get_domain_monitor_auth_stack(monitor_id => $monitor_id, dkim_selector => $dkim_selector)

Get current auth stack for monitor domain

### Example 
```perl
use Data::Dumper;
use MailSlurp::DomainMonitorControllerApi;
my $api_instance = MailSlurp::DomainMonitorControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $monitor_id = null; # string | 
my $dkim_selector = "dkim_selector_example"; # string | 

eval { 
    my $result = $api_instance->get_domain_monitor_auth_stack(monitor_id => $monitor_id, dkim_selector => $dkim_selector);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DomainMonitorControllerApi->get_domain_monitor_auth_stack: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **monitor_id** | [**string**]()|  | 
 **dkim_selector** | **string**|  | [optional] 

### Return type

[**CheckEmailAuthStackResults**](CheckEmailAuthStackResults)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_domain_monitor_email_verification**
> DomainMonitorEmailVerificationDto get_domain_monitor_email_verification(monitor_id => $monitor_id)

Get domain monitor email verification setup

### Example 
```perl
use Data::Dumper;
use MailSlurp::DomainMonitorControllerApi;
my $api_instance = MailSlurp::DomainMonitorControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $monitor_id = null; # string | 

eval { 
    my $result = $api_instance->get_domain_monitor_email_verification(monitor_id => $monitor_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DomainMonitorControllerApi->get_domain_monitor_email_verification: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **monitor_id** | [**string**]()|  | 

### Return type

[**DomainMonitorEmailVerificationDto**](DomainMonitorEmailVerificationDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_domain_monitor_insights**
> DomainMonitorInsightsDto get_domain_monitor_insights(monitor_id => $monitor_id, since => $since, before => $before)

Get monitor insights

### Example 
```perl
use Data::Dumper;
use MailSlurp::DomainMonitorControllerApi;
my $api_instance = MailSlurp::DomainMonitorControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $monitor_id = null; # string | 
my $since = DateTime->from_epoch(epoch => str2time('null')); # DateTime | 
my $before = DateTime->from_epoch(epoch => str2time('null')); # DateTime | 

eval { 
    my $result = $api_instance->get_domain_monitor_insights(monitor_id => $monitor_id, since => $since, before => $before);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DomainMonitorControllerApi->get_domain_monitor_insights: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **monitor_id** | [**string**]()|  | 
 **since** | **DateTime**|  | [optional] 
 **before** | **DateTime**|  | [optional] 

### Return type

[**DomainMonitorInsightsDto**](DomainMonitorInsightsDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_domain_monitor_observed_auth_samples**
> ARRAY[DomainMonitorObservedAuthSampleDto] get_domain_monitor_observed_auth_samples(monitor_id => $monitor_id)

List domain monitor observed authentication samples

### Example 
```perl
use Data::Dumper;
use MailSlurp::DomainMonitorControllerApi;
my $api_instance = MailSlurp::DomainMonitorControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $monitor_id = null; # string | 

eval { 
    my $result = $api_instance->get_domain_monitor_observed_auth_samples(monitor_id => $monitor_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DomainMonitorControllerApi->get_domain_monitor_observed_auth_samples: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **monitor_id** | [**string**]()|  | 

### Return type

[**ARRAY[DomainMonitorObservedAuthSampleDto]**](DomainMonitorObservedAuthSampleDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_domain_monitor_run**
> DomainMonitorRunDto get_domain_monitor_run(monitor_id => $monitor_id, run_id => $run_id)

Get monitor run

### Example 
```perl
use Data::Dumper;
use MailSlurp::DomainMonitorControllerApi;
my $api_instance = MailSlurp::DomainMonitorControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $monitor_id = null; # string | 
my $run_id = null; # string | 

eval { 
    my $result = $api_instance->get_domain_monitor_run(monitor_id => $monitor_id, run_id => $run_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DomainMonitorControllerApi->get_domain_monitor_run: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **monitor_id** | [**string**]()|  | 
 **run_id** | [**string**]()|  | 

### Return type

[**DomainMonitorRunDto**](DomainMonitorRunDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_domain_monitor_runs**
> ARRAY[DomainMonitorRunDto] get_domain_monitor_runs(monitor_id => $monitor_id, since => $since, before => $before, status => $status, limit => $limit)

List monitor runs

### Example 
```perl
use Data::Dumper;
use MailSlurp::DomainMonitorControllerApi;
my $api_instance = MailSlurp::DomainMonitorControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $monitor_id = null; # string | 
my $since = DateTime->from_epoch(epoch => str2time('null')); # DateTime | 
my $before = DateTime->from_epoch(epoch => str2time('null')); # DateTime | 
my $status = "status_example"; # string | 
my $limit = 56; # int | 

eval { 
    my $result = $api_instance->get_domain_monitor_runs(monitor_id => $monitor_id, since => $since, before => $before, status => $status, limit => $limit);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DomainMonitorControllerApi->get_domain_monitor_runs: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **monitor_id** | [**string**]()|  | 
 **since** | **DateTime**|  | [optional] 
 **before** | **DateTime**|  | [optional] 
 **status** | **string**|  | [optional] 
 **limit** | **int**|  | [optional] 

### Return type

[**ARRAY[DomainMonitorRunDto]**](DomainMonitorRunDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_domain_monitor_series**
> DomainMonitorSeriesDto get_domain_monitor_series(monitor_id => $monitor_id, since => $since, before => $before, bucket => $bucket)

Get monitor trend series

### Example 
```perl
use Data::Dumper;
use MailSlurp::DomainMonitorControllerApi;
my $api_instance = MailSlurp::DomainMonitorControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $monitor_id = null; # string | 
my $since = DateTime->from_epoch(epoch => str2time('null')); # DateTime | 
my $before = DateTime->from_epoch(epoch => str2time('null')); # DateTime | 
my $bucket = 'DAY'; # string | 

eval { 
    my $result = $api_instance->get_domain_monitor_series(monitor_id => $monitor_id, since => $since, before => $before, bucket => $bucket);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DomainMonitorControllerApi->get_domain_monitor_series: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **monitor_id** | [**string**]()|  | 
 **since** | **DateTime**|  | [optional] 
 **before** | **DateTime**|  | [optional] 
 **bucket** | **string**|  | [optional] [default to &#39;DAY&#39;]

### Return type

[**DomainMonitorSeriesDto**](DomainMonitorSeriesDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_domain_monitor_summary**
> DomainMonitorSummaryDto get_domain_monitor_summary(monitor_id => $monitor_id, dkim_selector => $dkim_selector)

Get domain monitor summary

### Example 
```perl
use Data::Dumper;
use MailSlurp::DomainMonitorControllerApi;
my $api_instance = MailSlurp::DomainMonitorControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $monitor_id = null; # string | 
my $dkim_selector = "dkim_selector_example"; # string | 

eval { 
    my $result = $api_instance->get_domain_monitor_summary(monitor_id => $monitor_id, dkim_selector => $dkim_selector);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DomainMonitorControllerApi->get_domain_monitor_summary: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **monitor_id** | [**string**]()|  | 
 **dkim_selector** | **string**|  | [optional] 

### Return type

[**DomainMonitorSummaryDto**](DomainMonitorSummaryDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_domain_monitors**
> ARRAY[DomainMonitorDto] get_domain_monitors()

List domain monitors

### Example 
```perl
use Data::Dumper;
use MailSlurp::DomainMonitorControllerApi;
my $api_instance = MailSlurp::DomainMonitorControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);


eval { 
    my $result = $api_instance->get_domain_monitors();
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DomainMonitorControllerApi->get_domain_monitors: $@\n";
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**ARRAY[DomainMonitorDto]**](DomainMonitorDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **run_domain_monitor_now**
> DomainMonitorRunNowResult run_domain_monitor_now(monitor_id => $monitor_id)

Run monitor now

### Example 
```perl
use Data::Dumper;
use MailSlurp::DomainMonitorControllerApi;
my $api_instance = MailSlurp::DomainMonitorControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $monitor_id = null; # string | 

eval { 
    my $result = $api_instance->run_domain_monitor_now(monitor_id => $monitor_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DomainMonitorControllerApi->run_domain_monitor_now: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **monitor_id** | [**string**]()|  | 

### Return type

[**DomainMonitorRunNowResult**](DomainMonitorRunNowResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **run_due_domain_monitors**
> DomainMonitorRunDueResult run_due_domain_monitors(max_runs => $max_runs)

Run due monitors for user

### Example 
```perl
use Data::Dumper;
use MailSlurp::DomainMonitorControllerApi;
my $api_instance = MailSlurp::DomainMonitorControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $max_runs = 56; # int | 

eval { 
    my $result = $api_instance->run_due_domain_monitors(max_runs => $max_runs);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DomainMonitorControllerApi->run_due_domain_monitors: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **max_runs** | **int**|  | [optional] 

### Return type

[**DomainMonitorRunDueResult**](DomainMonitorRunDueResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **update_domain_monitor**
> DomainMonitorDto update_domain_monitor(monitor_id => $monitor_id, update_domain_monitor_options => $update_domain_monitor_options)

Update domain monitor

### Example 
```perl
use Data::Dumper;
use MailSlurp::DomainMonitorControllerApi;
my $api_instance = MailSlurp::DomainMonitorControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $monitor_id = null; # string | 
my $update_domain_monitor_options = MailSlurp::Object::UpdateDomainMonitorOptions->new(); # UpdateDomainMonitorOptions | 

eval { 
    my $result = $api_instance->update_domain_monitor(monitor_id => $monitor_id, update_domain_monitor_options => $update_domain_monitor_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DomainMonitorControllerApi->update_domain_monitor: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **monitor_id** | [**string**]()|  | 
 **update_domain_monitor_options** | [**UpdateDomainMonitorOptions**](UpdateDomainMonitorOptions)|  | 

### Return type

[**DomainMonitorDto**](DomainMonitorDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)


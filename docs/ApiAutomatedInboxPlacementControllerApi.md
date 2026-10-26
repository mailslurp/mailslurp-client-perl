# MailSlurp::ApiAutomatedInboxPlacementControllerApi

## Load the API package
```perl
use MailSlurp::Object::ApiAutomatedInboxPlacementControllerApi;
```

All URIs are relative to *https://api.mailslurp.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_automated_inbox_placement_connection**](ApiAutomatedInboxPlacementControllerApi#create_automated_inbox_placement_connection) | **POST** /inbox-placement-tests/automations/connections | Create an encrypted sender connection
[**create_automated_inbox_placement_schedule**](ApiAutomatedInboxPlacementControllerApi#create_automated_inbox_placement_schedule) | **POST** /inbox-placement-tests/automations/schedules | Create an automated inbox placement schedule
[**delete_automated_inbox_placement_connection**](ApiAutomatedInboxPlacementControllerApi#delete_automated_inbox_placement_connection) | **DELETE** /inbox-placement-tests/automations/connections/{connectionId} | Disconnect a sender connection
[**delete_automated_inbox_placement_schedule**](ApiAutomatedInboxPlacementControllerApi#delete_automated_inbox_placement_schedule) | **DELETE** /inbox-placement-tests/automations/schedules/{scheduleId} | Delete an automated inbox placement schedule
[**get_automated_inbox_placement_connection**](ApiAutomatedInboxPlacementControllerApi#get_automated_inbox_placement_connection) | **GET** /inbox-placement-tests/automations/connections/{connectionId} | Get a sender connection
[**get_automated_inbox_placement_connections**](ApiAutomatedInboxPlacementControllerApi#get_automated_inbox_placement_connections) | **GET** /inbox-placement-tests/automations/connections | List sender connections
[**get_automated_inbox_placement_execution_events**](ApiAutomatedInboxPlacementControllerApi#get_automated_inbox_placement_execution_events) | **GET** /inbox-placement-tests/automations/schedules/{scheduleId}/executions/{executionId}/events | List non-secret execution events
[**get_automated_inbox_placement_executions**](ApiAutomatedInboxPlacementControllerApi#get_automated_inbox_placement_executions) | **GET** /inbox-placement-tests/automations/schedules/{scheduleId}/executions | List schedule executions
[**get_automated_inbox_placement_providers**](ApiAutomatedInboxPlacementControllerApi#get_automated_inbox_placement_providers) | **GET** /inbox-placement-tests/automations/providers | List automated inbox placement sender providers
[**get_automated_inbox_placement_schedule**](ApiAutomatedInboxPlacementControllerApi#get_automated_inbox_placement_schedule) | **GET** /inbox-placement-tests/automations/schedules/{scheduleId} | Get an automated inbox placement schedule
[**get_automated_inbox_placement_schedule_analytics_series**](ApiAutomatedInboxPlacementControllerApi#get_automated_inbox_placement_schedule_analytics_series) | **GET** /inbox-placement-tests/automations/schedules/{scheduleId}/analytics/series | Get automation inbox placement analytics over time
[**get_automated_inbox_placement_schedules**](ApiAutomatedInboxPlacementControllerApi#get_automated_inbox_placement_schedules) | **GET** /inbox-placement-tests/automations/schedules | List automated inbox placement schedules
[**rotate_automated_inbox_placement_connection_credentials**](ApiAutomatedInboxPlacementControllerApi#rotate_automated_inbox_placement_connection_credentials) | **POST** /inbox-placement-tests/automations/connections/{connectionId}/credentials | Rotate sender connection credentials
[**run_automated_inbox_placement_schedule**](ApiAutomatedInboxPlacementControllerApi#run_automated_inbox_placement_schedule) | **POST** /inbox-placement-tests/automations/schedules/{scheduleId}/run | Run an automated inbox placement schedule now
[**update_automated_inbox_placement_connection**](ApiAutomatedInboxPlacementControllerApi#update_automated_inbox_placement_connection) | **PATCH** /inbox-placement-tests/automations/connections/{connectionId} | Update a sender connection
[**update_automated_inbox_placement_schedule**](ApiAutomatedInboxPlacementControllerApi#update_automated_inbox_placement_schedule) | **PATCH** /inbox-placement-tests/automations/schedules/{scheduleId} | Update an automated inbox placement schedule
[**verify_automated_inbox_placement_connection**](ApiAutomatedInboxPlacementControllerApi#verify_automated_inbox_placement_connection) | **POST** /inbox-placement-tests/automations/connections/{connectionId}/verify | Verify a sender connection


# **create_automated_inbox_placement_connection**
> AutomatedInboxPlacementConnectionDto create_automated_inbox_placement_connection(create_automated_inbox_placement_connection_options => $create_automated_inbox_placement_connection_options)

Create an encrypted sender connection

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiAutomatedInboxPlacementControllerApi;
my $api_instance = MailSlurp::ApiAutomatedInboxPlacementControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $create_automated_inbox_placement_connection_options = MailSlurp::Object::CreateAutomatedInboxPlacementConnectionOptions->new(); # CreateAutomatedInboxPlacementConnectionOptions | 

eval { 
    my $result = $api_instance->create_automated_inbox_placement_connection(create_automated_inbox_placement_connection_options => $create_automated_inbox_placement_connection_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiAutomatedInboxPlacementControllerApi->create_automated_inbox_placement_connection: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_automated_inbox_placement_connection_options** | [**CreateAutomatedInboxPlacementConnectionOptions**](CreateAutomatedInboxPlacementConnectionOptions)|  | 

### Return type

[**AutomatedInboxPlacementConnectionDto**](AutomatedInboxPlacementConnectionDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **create_automated_inbox_placement_schedule**
> AutomatedInboxPlacementScheduleDto create_automated_inbox_placement_schedule(create_automated_inbox_placement_schedule_options => $create_automated_inbox_placement_schedule_options)

Create an automated inbox placement schedule

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiAutomatedInboxPlacementControllerApi;
my $api_instance = MailSlurp::ApiAutomatedInboxPlacementControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $create_automated_inbox_placement_schedule_options = MailSlurp::Object::CreateAutomatedInboxPlacementScheduleOptions->new(); # CreateAutomatedInboxPlacementScheduleOptions | 

eval { 
    my $result = $api_instance->create_automated_inbox_placement_schedule(create_automated_inbox_placement_schedule_options => $create_automated_inbox_placement_schedule_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiAutomatedInboxPlacementControllerApi->create_automated_inbox_placement_schedule: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_automated_inbox_placement_schedule_options** | [**CreateAutomatedInboxPlacementScheduleOptions**](CreateAutomatedInboxPlacementScheduleOptions)|  | 

### Return type

[**AutomatedInboxPlacementScheduleDto**](AutomatedInboxPlacementScheduleDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **delete_automated_inbox_placement_connection**
> delete_automated_inbox_placement_connection(connection_id => $connection_id)

Disconnect a sender connection

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiAutomatedInboxPlacementControllerApi;
my $api_instance = MailSlurp::ApiAutomatedInboxPlacementControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $connection_id = null; # string | 

eval { 
    $api_instance->delete_automated_inbox_placement_connection(connection_id => $connection_id);
};
if ($@) {
    warn "Exception when calling ApiAutomatedInboxPlacementControllerApi->delete_automated_inbox_placement_connection: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **connection_id** | [**string**]()|  | 

### Return type

void (empty response body)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **delete_automated_inbox_placement_schedule**
> delete_automated_inbox_placement_schedule(schedule_id => $schedule_id)

Delete an automated inbox placement schedule

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiAutomatedInboxPlacementControllerApi;
my $api_instance = MailSlurp::ApiAutomatedInboxPlacementControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $schedule_id = null; # string | 

eval { 
    $api_instance->delete_automated_inbox_placement_schedule(schedule_id => $schedule_id);
};
if ($@) {
    warn "Exception when calling ApiAutomatedInboxPlacementControllerApi->delete_automated_inbox_placement_schedule: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **schedule_id** | [**string**]()|  | 

### Return type

void (empty response body)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_automated_inbox_placement_connection**
> AutomatedInboxPlacementConnectionDto get_automated_inbox_placement_connection(connection_id => $connection_id)

Get a sender connection

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiAutomatedInboxPlacementControllerApi;
my $api_instance = MailSlurp::ApiAutomatedInboxPlacementControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $connection_id = null; # string | 

eval { 
    my $result = $api_instance->get_automated_inbox_placement_connection(connection_id => $connection_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiAutomatedInboxPlacementControllerApi->get_automated_inbox_placement_connection: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **connection_id** | [**string**]()|  | 

### Return type

[**AutomatedInboxPlacementConnectionDto**](AutomatedInboxPlacementConnectionDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_automated_inbox_placement_connections**
> ARRAY[AutomatedInboxPlacementConnectionDto] get_automated_inbox_placement_connections()

List sender connections

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiAutomatedInboxPlacementControllerApi;
my $api_instance = MailSlurp::ApiAutomatedInboxPlacementControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);


eval { 
    my $result = $api_instance->get_automated_inbox_placement_connections();
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiAutomatedInboxPlacementControllerApi->get_automated_inbox_placement_connections: $@\n";
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**ARRAY[AutomatedInboxPlacementConnectionDto]**](AutomatedInboxPlacementConnectionDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_automated_inbox_placement_execution_events**
> ARRAY[AutomatedInboxPlacementEventDto] get_automated_inbox_placement_execution_events(schedule_id => $schedule_id, execution_id => $execution_id)

List non-secret execution events

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiAutomatedInboxPlacementControllerApi;
my $api_instance = MailSlurp::ApiAutomatedInboxPlacementControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $schedule_id = null; # string | 
my $execution_id = null; # string | 

eval { 
    my $result = $api_instance->get_automated_inbox_placement_execution_events(schedule_id => $schedule_id, execution_id => $execution_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiAutomatedInboxPlacementControllerApi->get_automated_inbox_placement_execution_events: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **schedule_id** | [**string**]()|  | 
 **execution_id** | [**string**]()|  | 

### Return type

[**ARRAY[AutomatedInboxPlacementEventDto]**](AutomatedInboxPlacementEventDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_automated_inbox_placement_executions**
> ARRAY[AutomatedInboxPlacementExecutionDto] get_automated_inbox_placement_executions(schedule_id => $schedule_id, limit => $limit)

List schedule executions

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiAutomatedInboxPlacementControllerApi;
my $api_instance = MailSlurp::ApiAutomatedInboxPlacementControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $schedule_id = null; # string | 
my $limit = 50; # int | 

eval { 
    my $result = $api_instance->get_automated_inbox_placement_executions(schedule_id => $schedule_id, limit => $limit);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiAutomatedInboxPlacementControllerApi->get_automated_inbox_placement_executions: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **schedule_id** | [**string**]()|  | 
 **limit** | **int**|  | [optional] [default to 50]

### Return type

[**ARRAY[AutomatedInboxPlacementExecutionDto]**](AutomatedInboxPlacementExecutionDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_automated_inbox_placement_providers**
> ARRAY[AutomatedInboxPlacementProviderDto] get_automated_inbox_placement_providers()

List automated inbox placement sender providers

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiAutomatedInboxPlacementControllerApi;
my $api_instance = MailSlurp::ApiAutomatedInboxPlacementControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);


eval { 
    my $result = $api_instance->get_automated_inbox_placement_providers();
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiAutomatedInboxPlacementControllerApi->get_automated_inbox_placement_providers: $@\n";
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**ARRAY[AutomatedInboxPlacementProviderDto]**](AutomatedInboxPlacementProviderDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_automated_inbox_placement_schedule**
> AutomatedInboxPlacementScheduleDto get_automated_inbox_placement_schedule(schedule_id => $schedule_id)

Get an automated inbox placement schedule

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiAutomatedInboxPlacementControllerApi;
my $api_instance = MailSlurp::ApiAutomatedInboxPlacementControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $schedule_id = null; # string | 

eval { 
    my $result = $api_instance->get_automated_inbox_placement_schedule(schedule_id => $schedule_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiAutomatedInboxPlacementControllerApi->get_automated_inbox_placement_schedule: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **schedule_id** | [**string**]()|  | 

### Return type

[**AutomatedInboxPlacementScheduleDto**](AutomatedInboxPlacementScheduleDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_automated_inbox_placement_schedule_analytics_series**
> InboxPlacementAnalyticsSeriesDto get_automated_inbox_placement_schedule_analytics_series(schedule_id => $schedule_id, since => $since, before => $before, bucket => $bucket, run_limit => $run_limit)

Get automation inbox placement analytics over time

Returns chart-ready metrics for billed placement runs created by this schedule only.

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiAutomatedInboxPlacementControllerApi;
my $api_instance = MailSlurp::ApiAutomatedInboxPlacementControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $schedule_id = null; # string | 
my $since = DateTime->from_epoch(epoch => str2time('null')); # DateTime | 
my $before = DateTime->from_epoch(epoch => str2time('null')); # DateTime | 
my $bucket = 'DAY'; # string | 
my $run_limit = 56; # int | 

eval { 
    my $result = $api_instance->get_automated_inbox_placement_schedule_analytics_series(schedule_id => $schedule_id, since => $since, before => $before, bucket => $bucket, run_limit => $run_limit);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiAutomatedInboxPlacementControllerApi->get_automated_inbox_placement_schedule_analytics_series: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **schedule_id** | [**string**]()|  | 
 **since** | **DateTime**|  | [optional] 
 **before** | **DateTime**|  | [optional] 
 **bucket** | **string**|  | [optional] [default to &#39;DAY&#39;]
 **run_limit** | **int**|  | [optional] 

### Return type

[**InboxPlacementAnalyticsSeriesDto**](InboxPlacementAnalyticsSeriesDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_automated_inbox_placement_schedules**
> ARRAY[AutomatedInboxPlacementScheduleDto] get_automated_inbox_placement_schedules()

List automated inbox placement schedules

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiAutomatedInboxPlacementControllerApi;
my $api_instance = MailSlurp::ApiAutomatedInboxPlacementControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);


eval { 
    my $result = $api_instance->get_automated_inbox_placement_schedules();
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiAutomatedInboxPlacementControllerApi->get_automated_inbox_placement_schedules: $@\n";
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**ARRAY[AutomatedInboxPlacementScheduleDto]**](AutomatedInboxPlacementScheduleDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **rotate_automated_inbox_placement_connection_credentials**
> AutomatedInboxPlacementConnectionDto rotate_automated_inbox_placement_connection_credentials(connection_id => $connection_id, rotate_automated_inbox_placement_connection_credentials_options => $rotate_automated_inbox_placement_connection_credentials_options)

Rotate sender connection credentials

Verifies the replacement SMTP settings before atomically replacing the encrypted credential envelope. A failed verification leaves the existing connection unchanged.

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiAutomatedInboxPlacementControllerApi;
my $api_instance = MailSlurp::ApiAutomatedInboxPlacementControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $connection_id = null; # string | 
my $rotate_automated_inbox_placement_connection_credentials_options = MailSlurp::Object::RotateAutomatedInboxPlacementConnectionCredentialsOptions->new(); # RotateAutomatedInboxPlacementConnectionCredentialsOptions | 

eval { 
    my $result = $api_instance->rotate_automated_inbox_placement_connection_credentials(connection_id => $connection_id, rotate_automated_inbox_placement_connection_credentials_options => $rotate_automated_inbox_placement_connection_credentials_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiAutomatedInboxPlacementControllerApi->rotate_automated_inbox_placement_connection_credentials: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **connection_id** | [**string**]()|  | 
 **rotate_automated_inbox_placement_connection_credentials_options** | [**RotateAutomatedInboxPlacementConnectionCredentialsOptions**](RotateAutomatedInboxPlacementConnectionCredentialsOptions)|  | 

### Return type

[**AutomatedInboxPlacementConnectionDto**](AutomatedInboxPlacementConnectionDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **run_automated_inbox_placement_schedule**
> AutomatedInboxPlacementExecutionDto run_automated_inbox_placement_schedule(schedule_id => $schedule_id)

Run an automated inbox placement schedule now

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiAutomatedInboxPlacementControllerApi;
my $api_instance = MailSlurp::ApiAutomatedInboxPlacementControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $schedule_id = null; # string | 

eval { 
    my $result = $api_instance->run_automated_inbox_placement_schedule(schedule_id => $schedule_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiAutomatedInboxPlacementControllerApi->run_automated_inbox_placement_schedule: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **schedule_id** | [**string**]()|  | 

### Return type

[**AutomatedInboxPlacementExecutionDto**](AutomatedInboxPlacementExecutionDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **update_automated_inbox_placement_connection**
> AutomatedInboxPlacementConnectionDto update_automated_inbox_placement_connection(connection_id => $connection_id, update_automated_inbox_placement_connection_options => $update_automated_inbox_placement_connection_options)

Update a sender connection

Updates non-secret connection metadata. Use the credentials endpoint to replace SMTP credentials or transport settings.

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiAutomatedInboxPlacementControllerApi;
my $api_instance = MailSlurp::ApiAutomatedInboxPlacementControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $connection_id = null; # string | 
my $update_automated_inbox_placement_connection_options = MailSlurp::Object::UpdateAutomatedInboxPlacementConnectionOptions->new(); # UpdateAutomatedInboxPlacementConnectionOptions | 

eval { 
    my $result = $api_instance->update_automated_inbox_placement_connection(connection_id => $connection_id, update_automated_inbox_placement_connection_options => $update_automated_inbox_placement_connection_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiAutomatedInboxPlacementControllerApi->update_automated_inbox_placement_connection: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **connection_id** | [**string**]()|  | 
 **update_automated_inbox_placement_connection_options** | [**UpdateAutomatedInboxPlacementConnectionOptions**](UpdateAutomatedInboxPlacementConnectionOptions)|  | 

### Return type

[**AutomatedInboxPlacementConnectionDto**](AutomatedInboxPlacementConnectionDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **update_automated_inbox_placement_schedule**
> AutomatedInboxPlacementScheduleDto update_automated_inbox_placement_schedule(schedule_id => $schedule_id, update_automated_inbox_placement_schedule_options => $update_automated_inbox_placement_schedule_options)

Update an automated inbox placement schedule

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiAutomatedInboxPlacementControllerApi;
my $api_instance = MailSlurp::ApiAutomatedInboxPlacementControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $schedule_id = null; # string | 
my $update_automated_inbox_placement_schedule_options = MailSlurp::Object::UpdateAutomatedInboxPlacementScheduleOptions->new(); # UpdateAutomatedInboxPlacementScheduleOptions | 

eval { 
    my $result = $api_instance->update_automated_inbox_placement_schedule(schedule_id => $schedule_id, update_automated_inbox_placement_schedule_options => $update_automated_inbox_placement_schedule_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiAutomatedInboxPlacementControllerApi->update_automated_inbox_placement_schedule: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **schedule_id** | [**string**]()|  | 
 **update_automated_inbox_placement_schedule_options** | [**UpdateAutomatedInboxPlacementScheduleOptions**](UpdateAutomatedInboxPlacementScheduleOptions)|  | 

### Return type

[**AutomatedInboxPlacementScheduleDto**](AutomatedInboxPlacementScheduleDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **verify_automated_inbox_placement_connection**
> AutomatedInboxPlacementConnectionDto verify_automated_inbox_placement_connection(connection_id => $connection_id)

Verify a sender connection

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiAutomatedInboxPlacementControllerApi;
my $api_instance = MailSlurp::ApiAutomatedInboxPlacementControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $connection_id = null; # string | 

eval { 
    my $result = $api_instance->verify_automated_inbox_placement_connection(connection_id => $connection_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiAutomatedInboxPlacementControllerApi->verify_automated_inbox_placement_connection: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **connection_id** | [**string**]()|  | 

### Return type

[**AutomatedInboxPlacementConnectionDto**](AutomatedInboxPlacementConnectionDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)


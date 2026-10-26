# MailSlurp::DomainMonitorPostmasterControllerApi

## Load the API package
```perl
use MailSlurp::Object::DomainMonitorPostmasterControllerApi;
```

All URIs are relative to *https://api.mailslurp.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_domain_monitor_postmaster_connection**](DomainMonitorPostmasterControllerApi#create_domain_monitor_postmaster_connection) | **POST** /domain-monitor/postmaster/connect | Create Postmaster OAuth connection URL
[**delete_domain_monitor_postmaster_connection**](DomainMonitorPostmasterControllerApi#delete_domain_monitor_postmaster_connection) | **DELETE** /domain-monitor/postmaster/connection | Disconnect Postmaster OAuth
[**exchange_domain_monitor_postmaster_code**](DomainMonitorPostmasterControllerApi#exchange_domain_monitor_postmaster_code) | **POST** /domain-monitor/postmaster/oauth-exchange | Exchange Postmaster OAuth authorization code
[**get_domain_monitor_postmaster_connection**](DomainMonitorPostmasterControllerApi#get_domain_monitor_postmaster_connection) | **GET** /domain-monitor/postmaster/connection | Get Postmaster connection status
[**get_domain_monitor_postmaster_domains**](DomainMonitorPostmasterControllerApi#get_domain_monitor_postmaster_domains) | **GET** /domain-monitor/postmaster/domains | List local Postmaster domain snapshots
[**get_domain_monitor_postmaster_traffic_stats**](DomainMonitorPostmasterControllerApi#get_domain_monitor_postmaster_traffic_stats) | **GET** /domain-monitor/postmaster/domains/{domain}/traffic-stats | Get local Postmaster traffic stats
[**sync_domain_monitor_postmaster_domains**](DomainMonitorPostmasterControllerApi#sync_domain_monitor_postmaster_domains) | **POST** /domain-monitor/postmaster/domains/sync | Sync Postmaster domains
[**sync_domain_monitor_postmaster_traffic_stats**](DomainMonitorPostmasterControllerApi#sync_domain_monitor_postmaster_traffic_stats) | **POST** /domain-monitor/postmaster/domains/{domain}/traffic-stats/sync | Sync Postmaster traffic stats


# **create_domain_monitor_postmaster_connection**
> CreatePostmasterConnectionResult create_domain_monitor_postmaster_connection(create_postmaster_connection_options => $create_postmaster_connection_options)

Create Postmaster OAuth connection URL

### Example 
```perl
use Data::Dumper;
use MailSlurp::DomainMonitorPostmasterControllerApi;
my $api_instance = MailSlurp::DomainMonitorPostmasterControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $create_postmaster_connection_options = MailSlurp::Object::CreatePostmasterConnectionOptions->new(); # CreatePostmasterConnectionOptions | 

eval { 
    my $result = $api_instance->create_domain_monitor_postmaster_connection(create_postmaster_connection_options => $create_postmaster_connection_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DomainMonitorPostmasterControllerApi->create_domain_monitor_postmaster_connection: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_postmaster_connection_options** | [**CreatePostmasterConnectionOptions**](CreatePostmasterConnectionOptions)|  | 

### Return type

[**CreatePostmasterConnectionResult**](CreatePostmasterConnectionResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **delete_domain_monitor_postmaster_connection**
> delete_domain_monitor_postmaster_connection()

Disconnect Postmaster OAuth

### Example 
```perl
use Data::Dumper;
use MailSlurp::DomainMonitorPostmasterControllerApi;
my $api_instance = MailSlurp::DomainMonitorPostmasterControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);


eval { 
    $api_instance->delete_domain_monitor_postmaster_connection();
};
if ($@) {
    warn "Exception when calling DomainMonitorPostmasterControllerApi->delete_domain_monitor_postmaster_connection: $@\n";
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

void (empty response body)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **exchange_domain_monitor_postmaster_code**
> PostmasterConnectionDto exchange_domain_monitor_postmaster_code(exchange_postmaster_code_options => $exchange_postmaster_code_options)

Exchange Postmaster OAuth authorization code

### Example 
```perl
use Data::Dumper;
use MailSlurp::DomainMonitorPostmasterControllerApi;
my $api_instance = MailSlurp::DomainMonitorPostmasterControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $exchange_postmaster_code_options = MailSlurp::Object::ExchangePostmasterCodeOptions->new(); # ExchangePostmasterCodeOptions | 

eval { 
    my $result = $api_instance->exchange_domain_monitor_postmaster_code(exchange_postmaster_code_options => $exchange_postmaster_code_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DomainMonitorPostmasterControllerApi->exchange_domain_monitor_postmaster_code: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **exchange_postmaster_code_options** | [**ExchangePostmasterCodeOptions**](ExchangePostmasterCodeOptions)|  | 

### Return type

[**PostmasterConnectionDto**](PostmasterConnectionDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_domain_monitor_postmaster_connection**
> PostmasterConnectionStatusDto get_domain_monitor_postmaster_connection()

Get Postmaster connection status

### Example 
```perl
use Data::Dumper;
use MailSlurp::DomainMonitorPostmasterControllerApi;
my $api_instance = MailSlurp::DomainMonitorPostmasterControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);


eval { 
    my $result = $api_instance->get_domain_monitor_postmaster_connection();
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DomainMonitorPostmasterControllerApi->get_domain_monitor_postmaster_connection: $@\n";
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**PostmasterConnectionStatusDto**](PostmasterConnectionStatusDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_domain_monitor_postmaster_domains**
> ARRAY[PostmasterDomainDto] get_domain_monitor_postmaster_domains()

List local Postmaster domain snapshots

### Example 
```perl
use Data::Dumper;
use MailSlurp::DomainMonitorPostmasterControllerApi;
my $api_instance = MailSlurp::DomainMonitorPostmasterControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);


eval { 
    my $result = $api_instance->get_domain_monitor_postmaster_domains();
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DomainMonitorPostmasterControllerApi->get_domain_monitor_postmaster_domains: $@\n";
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**ARRAY[PostmasterDomainDto]**](PostmasterDomainDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_domain_monitor_postmaster_traffic_stats**
> PostmasterTrafficStatsListDto get_domain_monitor_postmaster_traffic_stats(domain => $domain, start_date => $start_date, end_date => $end_date)

Get local Postmaster traffic stats

### Example 
```perl
use Data::Dumper;
use MailSlurp::DomainMonitorPostmasterControllerApi;
my $api_instance = MailSlurp::DomainMonitorPostmasterControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $domain = "domain_example"; # string | 
my $start_date = DateTime->from_epoch(epoch => str2time('null')); # DateTime | 
my $end_date = DateTime->from_epoch(epoch => str2time('null')); # DateTime | 

eval { 
    my $result = $api_instance->get_domain_monitor_postmaster_traffic_stats(domain => $domain, start_date => $start_date, end_date => $end_date);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DomainMonitorPostmasterControllerApi->get_domain_monitor_postmaster_traffic_stats: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain** | **string**|  | 
 **start_date** | **DateTime**|  | [optional] 
 **end_date** | **DateTime**|  | [optional] 

### Return type

[**PostmasterTrafficStatsListDto**](PostmasterTrafficStatsListDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **sync_domain_monitor_postmaster_domains**
> ARRAY[PostmasterDomainDto] sync_domain_monitor_postmaster_domains()

Sync Postmaster domains

### Example 
```perl
use Data::Dumper;
use MailSlurp::DomainMonitorPostmasterControllerApi;
my $api_instance = MailSlurp::DomainMonitorPostmasterControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);


eval { 
    my $result = $api_instance->sync_domain_monitor_postmaster_domains();
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DomainMonitorPostmasterControllerApi->sync_domain_monitor_postmaster_domains: $@\n";
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**ARRAY[PostmasterDomainDto]**](PostmasterDomainDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **sync_domain_monitor_postmaster_traffic_stats**
> PostmasterTrafficStatsListDto sync_domain_monitor_postmaster_traffic_stats(domain => $domain, start_date => $start_date, end_date => $end_date)

Sync Postmaster traffic stats

### Example 
```perl
use Data::Dumper;
use MailSlurp::DomainMonitorPostmasterControllerApi;
my $api_instance = MailSlurp::DomainMonitorPostmasterControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $domain = "domain_example"; # string | 
my $start_date = DateTime->from_epoch(epoch => str2time('null')); # DateTime | 
my $end_date = DateTime->from_epoch(epoch => str2time('null')); # DateTime | 

eval { 
    my $result = $api_instance->sync_domain_monitor_postmaster_traffic_stats(domain => $domain, start_date => $start_date, end_date => $end_date);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DomainMonitorPostmasterControllerApi->sync_domain_monitor_postmaster_traffic_stats: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain** | **string**|  | 
 **start_date** | **DateTime**|  | [optional] 
 **end_date** | **DateTime**|  | [optional] 

### Return type

[**PostmasterTrafficStatsListDto**](PostmasterTrafficStatsListDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)


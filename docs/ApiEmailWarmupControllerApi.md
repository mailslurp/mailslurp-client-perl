# MailSlurp::ApiEmailWarmupControllerApi

## Load the API package
```perl
use MailSlurp::Object::ApiEmailWarmupControllerApi;
```

All URIs are relative to *https://api.mailslurp.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_email_warmup_program**](ApiEmailWarmupControllerApi#create_email_warmup_program) | **POST** /email-warmup/programs | Create an email warmup program
[**delete_email_warmup_program**](ApiEmailWarmupControllerApi#delete_email_warmup_program) | **DELETE** /email-warmup/programs/{programId} | Delete an email warmup program
[**delete_email_warmup_sender_seats**](ApiEmailWarmupControllerApi#delete_email_warmup_sender_seats) | **DELETE** /email-warmup/programs/sender-seats | Cancel purchased email warmup sender seats
[**get_email_warmup_overview**](ApiEmailWarmupControllerApi#get_email_warmup_overview) | **GET** /email-warmup/programs/overview | Get operational email warmup activity and program progress
[**get_email_warmup_placement_checks**](ApiEmailWarmupControllerApi#get_email_warmup_placement_checks) | **GET** /email-warmup/programs/{programId}/placement-checks | List Gmail and Outlook placement checks for an email warmup program
[**get_email_warmup_program**](ApiEmailWarmupControllerApi#get_email_warmup_program) | **GET** /email-warmup/programs/{programId} | Get an email warmup program
[**get_email_warmup_program_analytics**](ApiEmailWarmupControllerApi#get_email_warmup_program_analytics) | **GET** /email-warmup/programs/{programId}/analytics | Get email warmup program progress and daily activity
[**get_email_warmup_programs**](ApiEmailWarmupControllerApi#get_email_warmup_programs) | **GET** /email-warmup/programs | List email warmup programs
[**get_email_warmup_readiness**](ApiEmailWarmupControllerApi#get_email_warmup_readiness) | **GET** /email-warmup/programs/{programId}/readiness | Get warmup readiness, adaptive pacing, and sender-health signals
[**get_email_warmup_slots**](ApiEmailWarmupControllerApi#get_email_warmup_slots) | **GET** /email-warmup/programs/{programId}/slots | List scheduled email warmup slots
[**get_email_warmup_usage**](ApiEmailWarmupControllerApi#get_email_warmup_usage) | **GET** /email-warmup/programs/usage | Get email warmup sender capacity, included credits, and billable usage
[**pause_email_warmup_program**](ApiEmailWarmupControllerApi#pause_email_warmup_program) | **POST** /email-warmup/programs/{programId}/pause | Pause an email warmup program
[**resume_email_warmup_program**](ApiEmailWarmupControllerApi#resume_email_warmup_program) | **POST** /email-warmup/programs/{programId}/resume | Resume an email warmup program
[**retry_email_warmup_program**](ApiEmailWarmupControllerApi#retry_email_warmup_program) | **POST** /email-warmup/programs/{programId}/retry | Retry a system-paused email warmup program
[**start_email_warmup_program**](ApiEmailWarmupControllerApi#start_email_warmup_program) | **POST** /email-warmup/programs/{programId}/start | Start an email warmup program
[**stop_email_warmup_program**](ApiEmailWarmupControllerApi#stop_email_warmup_program) | **POST** /email-warmup/programs/{programId}/stop | Stop an email warmup program
[**update_email_warmup_program**](ApiEmailWarmupControllerApi#update_email_warmup_program) | **PUT** /email-warmup/programs/{programId} | Update a draft email warmup program
[**update_email_warmup_sender_seats**](ApiEmailWarmupControllerApi#update_email_warmup_sender_seats) | **PUT** /email-warmup/programs/sender-seats | Update purchased email warmup sender seats


# **create_email_warmup_program**
> EmailWarmupProgramDto create_email_warmup_program(create_email_warmup_program_options => $create_email_warmup_program_options)

Create an email warmup program

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiEmailWarmupControllerApi;
my $api_instance = MailSlurp::ApiEmailWarmupControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $create_email_warmup_program_options = MailSlurp::Object::CreateEmailWarmupProgramOptions->new(); # CreateEmailWarmupProgramOptions | 

eval { 
    my $result = $api_instance->create_email_warmup_program(create_email_warmup_program_options => $create_email_warmup_program_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiEmailWarmupControllerApi->create_email_warmup_program: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_email_warmup_program_options** | [**CreateEmailWarmupProgramOptions**](CreateEmailWarmupProgramOptions)|  | 

### Return type

[**EmailWarmupProgramDto**](EmailWarmupProgramDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **delete_email_warmup_program**
> delete_email_warmup_program(program_id => $program_id, email_warmup_program_command_options => $email_warmup_program_command_options)

Delete an email warmup program

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiEmailWarmupControllerApi;
my $api_instance = MailSlurp::ApiEmailWarmupControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $program_id = null; # string | 
my $email_warmup_program_command_options = MailSlurp::Object::EmailWarmupProgramCommandOptions->new(); # EmailWarmupProgramCommandOptions | 

eval { 
    $api_instance->delete_email_warmup_program(program_id => $program_id, email_warmup_program_command_options => $email_warmup_program_command_options);
};
if ($@) {
    warn "Exception when calling ApiEmailWarmupControllerApi->delete_email_warmup_program: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **program_id** | [**string**]()|  | 
 **email_warmup_program_command_options** | [**EmailWarmupProgramCommandOptions**](EmailWarmupProgramCommandOptions)|  | 

### Return type

void (empty response body)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **delete_email_warmup_sender_seats**
> EmailWarmupUsageSummaryDto delete_email_warmup_sender_seats()

Cancel purchased email warmup sender seats

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiEmailWarmupControllerApi;
my $api_instance = MailSlurp::ApiEmailWarmupControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);


eval { 
    my $result = $api_instance->delete_email_warmup_sender_seats();
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiEmailWarmupControllerApi->delete_email_warmup_sender_seats: $@\n";
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**EmailWarmupUsageSummaryDto**](EmailWarmupUsageSummaryDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_email_warmup_overview**
> EmailWarmupOverviewDto get_email_warmup_overview(days => $days)

Get operational email warmup activity and program progress

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiEmailWarmupControllerApi;
my $api_instance = MailSlurp::ApiEmailWarmupControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $days = 30; # int | 

eval { 
    my $result = $api_instance->get_email_warmup_overview(days => $days);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiEmailWarmupControllerApi->get_email_warmup_overview: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **days** | **int**|  | [optional] [default to 30]

### Return type

[**EmailWarmupOverviewDto**](EmailWarmupOverviewDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_email_warmup_placement_checks**
> ARRAY[EmailWarmupPlacementCheckDto] get_email_warmup_placement_checks(program_id => $program_id)

List Gmail and Outlook placement checks for an email warmup program

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiEmailWarmupControllerApi;
my $api_instance = MailSlurp::ApiEmailWarmupControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $program_id = null; # string | 

eval { 
    my $result = $api_instance->get_email_warmup_placement_checks(program_id => $program_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiEmailWarmupControllerApi->get_email_warmup_placement_checks: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **program_id** | [**string**]()|  | 

### Return type

[**ARRAY[EmailWarmupPlacementCheckDto]**](EmailWarmupPlacementCheckDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_email_warmup_program**
> EmailWarmupProgramDto get_email_warmup_program(program_id => $program_id)

Get an email warmup program

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiEmailWarmupControllerApi;
my $api_instance = MailSlurp::ApiEmailWarmupControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $program_id = null; # string | 

eval { 
    my $result = $api_instance->get_email_warmup_program(program_id => $program_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiEmailWarmupControllerApi->get_email_warmup_program: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **program_id** | [**string**]()|  | 

### Return type

[**EmailWarmupProgramDto**](EmailWarmupProgramDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_email_warmup_program_analytics**
> EmailWarmupProgramAnalyticsDto get_email_warmup_program_analytics(program_id => $program_id, days => $days)

Get email warmup program progress and daily activity

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiEmailWarmupControllerApi;
my $api_instance = MailSlurp::ApiEmailWarmupControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $program_id = null; # string | 
my $days = 30; # int | 

eval { 
    my $result = $api_instance->get_email_warmup_program_analytics(program_id => $program_id, days => $days);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiEmailWarmupControllerApi->get_email_warmup_program_analytics: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **program_id** | [**string**]()|  | 
 **days** | **int**|  | [optional] [default to 30]

### Return type

[**EmailWarmupProgramAnalyticsDto**](EmailWarmupProgramAnalyticsDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_email_warmup_programs**
> EmailWarmupProgramPageDto get_email_warmup_programs(page => $page, size => $size)

List email warmup programs

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiEmailWarmupControllerApi;
my $api_instance = MailSlurp::ApiEmailWarmupControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $page = 0; # int | 
my $size = 20; # int | 

eval { 
    my $result = $api_instance->get_email_warmup_programs(page => $page, size => $size);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiEmailWarmupControllerApi->get_email_warmup_programs: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**|  | [optional] [default to 0]
 **size** | **int**|  | [optional] [default to 20]

### Return type

[**EmailWarmupProgramPageDto**](EmailWarmupProgramPageDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_email_warmup_readiness**
> EmailWarmupReadinessDto get_email_warmup_readiness(program_id => $program_id)

Get warmup readiness, adaptive pacing, and sender-health signals

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiEmailWarmupControllerApi;
my $api_instance = MailSlurp::ApiEmailWarmupControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $program_id = null; # string | 

eval { 
    my $result = $api_instance->get_email_warmup_readiness(program_id => $program_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiEmailWarmupControllerApi->get_email_warmup_readiness: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **program_id** | [**string**]()|  | 

### Return type

[**EmailWarmupReadinessDto**](EmailWarmupReadinessDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_email_warmup_slots**
> EmailWarmupSendSlotPageDto get_email_warmup_slots(program_id => $program_id, page => $page, size => $size)

List scheduled email warmup slots

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiEmailWarmupControllerApi;
my $api_instance = MailSlurp::ApiEmailWarmupControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $program_id = null; # string | 
my $page = 0; # int | 
my $size = 50; # int | 

eval { 
    my $result = $api_instance->get_email_warmup_slots(program_id => $program_id, page => $page, size => $size);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiEmailWarmupControllerApi->get_email_warmup_slots: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **program_id** | [**string**]()|  | 
 **page** | **int**|  | [optional] [default to 0]
 **size** | **int**|  | [optional] [default to 50]

### Return type

[**EmailWarmupSendSlotPageDto**](EmailWarmupSendSlotPageDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_email_warmup_usage**
> EmailWarmupUsageSummaryDto get_email_warmup_usage()

Get email warmup sender capacity, included credits, and billable usage

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiEmailWarmupControllerApi;
my $api_instance = MailSlurp::ApiEmailWarmupControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);


eval { 
    my $result = $api_instance->get_email_warmup_usage();
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiEmailWarmupControllerApi->get_email_warmup_usage: $@\n";
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**EmailWarmupUsageSummaryDto**](EmailWarmupUsageSummaryDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **pause_email_warmup_program**
> EmailWarmupProgramDto pause_email_warmup_program(program_id => $program_id, email_warmup_program_command_options => $email_warmup_program_command_options)

Pause an email warmup program

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiEmailWarmupControllerApi;
my $api_instance = MailSlurp::ApiEmailWarmupControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $program_id = null; # string | 
my $email_warmup_program_command_options = MailSlurp::Object::EmailWarmupProgramCommandOptions->new(); # EmailWarmupProgramCommandOptions | 

eval { 
    my $result = $api_instance->pause_email_warmup_program(program_id => $program_id, email_warmup_program_command_options => $email_warmup_program_command_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiEmailWarmupControllerApi->pause_email_warmup_program: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **program_id** | [**string**]()|  | 
 **email_warmup_program_command_options** | [**EmailWarmupProgramCommandOptions**](EmailWarmupProgramCommandOptions)|  | 

### Return type

[**EmailWarmupProgramDto**](EmailWarmupProgramDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **resume_email_warmup_program**
> EmailWarmupProgramDto resume_email_warmup_program(program_id => $program_id, email_warmup_program_command_options => $email_warmup_program_command_options)

Resume an email warmup program

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiEmailWarmupControllerApi;
my $api_instance = MailSlurp::ApiEmailWarmupControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $program_id = null; # string | 
my $email_warmup_program_command_options = MailSlurp::Object::EmailWarmupProgramCommandOptions->new(); # EmailWarmupProgramCommandOptions | 

eval { 
    my $result = $api_instance->resume_email_warmup_program(program_id => $program_id, email_warmup_program_command_options => $email_warmup_program_command_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiEmailWarmupControllerApi->resume_email_warmup_program: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **program_id** | [**string**]()|  | 
 **email_warmup_program_command_options** | [**EmailWarmupProgramCommandOptions**](EmailWarmupProgramCommandOptions)|  | 

### Return type

[**EmailWarmupProgramDto**](EmailWarmupProgramDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **retry_email_warmup_program**
> EmailWarmupProgramDto retry_email_warmup_program(program_id => $program_id, email_warmup_program_command_options => $email_warmup_program_command_options)

Retry a system-paused email warmup program

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiEmailWarmupControllerApi;
my $api_instance = MailSlurp::ApiEmailWarmupControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $program_id = null; # string | 
my $email_warmup_program_command_options = MailSlurp::Object::EmailWarmupProgramCommandOptions->new(); # EmailWarmupProgramCommandOptions | 

eval { 
    my $result = $api_instance->retry_email_warmup_program(program_id => $program_id, email_warmup_program_command_options => $email_warmup_program_command_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiEmailWarmupControllerApi->retry_email_warmup_program: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **program_id** | [**string**]()|  | 
 **email_warmup_program_command_options** | [**EmailWarmupProgramCommandOptions**](EmailWarmupProgramCommandOptions)|  | 

### Return type

[**EmailWarmupProgramDto**](EmailWarmupProgramDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **start_email_warmup_program**
> EmailWarmupProgramDto start_email_warmup_program(program_id => $program_id, email_warmup_program_command_options => $email_warmup_program_command_options)

Start an email warmup program

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiEmailWarmupControllerApi;
my $api_instance = MailSlurp::ApiEmailWarmupControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $program_id = null; # string | 
my $email_warmup_program_command_options = MailSlurp::Object::EmailWarmupProgramCommandOptions->new(); # EmailWarmupProgramCommandOptions | 

eval { 
    my $result = $api_instance->start_email_warmup_program(program_id => $program_id, email_warmup_program_command_options => $email_warmup_program_command_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiEmailWarmupControllerApi->start_email_warmup_program: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **program_id** | [**string**]()|  | 
 **email_warmup_program_command_options** | [**EmailWarmupProgramCommandOptions**](EmailWarmupProgramCommandOptions)|  | 

### Return type

[**EmailWarmupProgramDto**](EmailWarmupProgramDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **stop_email_warmup_program**
> EmailWarmupProgramDto stop_email_warmup_program(program_id => $program_id, email_warmup_program_command_options => $email_warmup_program_command_options)

Stop an email warmup program

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiEmailWarmupControllerApi;
my $api_instance = MailSlurp::ApiEmailWarmupControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $program_id = null; # string | 
my $email_warmup_program_command_options = MailSlurp::Object::EmailWarmupProgramCommandOptions->new(); # EmailWarmupProgramCommandOptions | 

eval { 
    my $result = $api_instance->stop_email_warmup_program(program_id => $program_id, email_warmup_program_command_options => $email_warmup_program_command_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiEmailWarmupControllerApi->stop_email_warmup_program: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **program_id** | [**string**]()|  | 
 **email_warmup_program_command_options** | [**EmailWarmupProgramCommandOptions**](EmailWarmupProgramCommandOptions)|  | 

### Return type

[**EmailWarmupProgramDto**](EmailWarmupProgramDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **update_email_warmup_program**
> EmailWarmupProgramDto update_email_warmup_program(program_id => $program_id, update_email_warmup_program_options => $update_email_warmup_program_options)

Update a draft email warmup program

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiEmailWarmupControllerApi;
my $api_instance = MailSlurp::ApiEmailWarmupControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $program_id = null; # string | 
my $update_email_warmup_program_options = MailSlurp::Object::UpdateEmailWarmupProgramOptions->new(); # UpdateEmailWarmupProgramOptions | 

eval { 
    my $result = $api_instance->update_email_warmup_program(program_id => $program_id, update_email_warmup_program_options => $update_email_warmup_program_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiEmailWarmupControllerApi->update_email_warmup_program: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **program_id** | [**string**]()|  | 
 **update_email_warmup_program_options** | [**UpdateEmailWarmupProgramOptions**](UpdateEmailWarmupProgramOptions)|  | 

### Return type

[**EmailWarmupProgramDto**](EmailWarmupProgramDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **update_email_warmup_sender_seats**
> EmailWarmupUsageSummaryDto update_email_warmup_sender_seats(update_email_warmup_sender_seats_options => $update_email_warmup_sender_seats_options)

Update purchased email warmup sender seats

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiEmailWarmupControllerApi;
my $api_instance = MailSlurp::ApiEmailWarmupControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $update_email_warmup_sender_seats_options = MailSlurp::Object::UpdateEmailWarmupSenderSeatsOptions->new(); # UpdateEmailWarmupSenderSeatsOptions | 

eval { 
    my $result = $api_instance->update_email_warmup_sender_seats(update_email_warmup_sender_seats_options => $update_email_warmup_sender_seats_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiEmailWarmupControllerApi->update_email_warmup_sender_seats: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **update_email_warmup_sender_seats_options** | [**UpdateEmailWarmupSenderSeatsOptions**](UpdateEmailWarmupSenderSeatsOptions)|  | 

### Return type

[**EmailWarmupUsageSummaryDto**](EmailWarmupUsageSummaryDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)


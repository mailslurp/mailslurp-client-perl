# MailSlurp::UserControllerApi

## Load the API package
```perl
use MailSlurp::Object::UserControllerApi;
```

All URIs are relative to *https://api.mailslurp.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_inbox_retention_policy**](UserControllerApi#create_inbox_retention_policy) | **POST** /user/inbox-retention-policies | 
[**create_inbox_retention_policy_run**](UserControllerApi#create_inbox_retention_policy_run) | **POST** /user/inbox-retention-policies/account/run | 
[**create_or_update_inbox_retention_policy_for_account**](UserControllerApi#create_or_update_inbox_retention_policy_for_account) | **POST** /user/inbox-retention-policies/account | 
[**delete_inbox_retention_policy**](UserControllerApi#delete_inbox_retention_policy) | **DELETE** /user/inbox-retention-policies/{policyId} | 
[**delete_inbox_retention_policy_for_account**](UserControllerApi#delete_inbox_retention_policy_for_account) | **DELETE** /user/inbox-retention-policies/account | 
[**get_entity_automations**](UserControllerApi#get_entity_automations) | **GET** /user/automations | 
[**get_entity_events**](UserControllerApi#get_entity_events) | **GET** /user/events | 
[**get_entity_favorites**](UserControllerApi#get_entity_favorites) | **GET** /user/favorites | 
[**get_inbox_retention_policy**](UserControllerApi#get_inbox_retention_policy) | **GET** /user/inbox-retention-policies/{policyId} | 
[**get_inbox_retention_policy_for_account**](UserControllerApi#get_inbox_retention_policy_for_account) | **GET** /user/inbox-retention-policies/account | 
[**get_inbox_retention_policy_run**](UserControllerApi#get_inbox_retention_policy_run) | **GET** /user/inbox-retention-policies/runs/{runId} | 
[**get_inbox_retention_policy_runs**](UserControllerApi#get_inbox_retention_policy_runs) | **GET** /user/inbox-retention-policies/runs | 
[**get_json_property_as_string**](UserControllerApi#get_json_property_as_string) | **POST** /user/json/pluck | 
[**get_user_info**](UserControllerApi#get_user_info) | **GET** /user/info | 
[**get_user_storage_insights**](UserControllerApi#get_user_storage_insights) | **GET** /user/storage/insights | 
[**list_inbox_retention_policies**](UserControllerApi#list_inbox_retention_policies) | **GET** /user/inbox-retention-policies | 
[**update_inbox_retention_policy**](UserControllerApi#update_inbox_retention_policy) | **PUT** /user/inbox-retention-policies/{policyId} | 


# **create_inbox_retention_policy**
> InboxRetentionPolicyDto create_inbox_retention_policy(create_inbox_retention_policy_options => $create_inbox_retention_policy_options)



Create an inbox retention policy for your account

### Example 
```perl
use Data::Dumper;
use MailSlurp::UserControllerApi;
my $api_instance = MailSlurp::UserControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $create_inbox_retention_policy_options = MailSlurp::Object::CreateInboxRetentionPolicyOptions->new(); # CreateInboxRetentionPolicyOptions | 

eval { 
    my $result = $api_instance->create_inbox_retention_policy(create_inbox_retention_policy_options => $create_inbox_retention_policy_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling UserControllerApi->create_inbox_retention_policy: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_inbox_retention_policy_options** | [**CreateInboxRetentionPolicyOptions**](CreateInboxRetentionPolicyOptions)|  | 

### Return type

[**InboxRetentionPolicyDto**](InboxRetentionPolicyDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **create_inbox_retention_policy_run**
> InboxRetentionPolicyRunDto create_inbox_retention_policy_run()



Start an asynchronous inbox retention policy run for your account

### Example 
```perl
use Data::Dumper;
use MailSlurp::UserControllerApi;
my $api_instance = MailSlurp::UserControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);


eval { 
    my $result = $api_instance->create_inbox_retention_policy_run();
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling UserControllerApi->create_inbox_retention_policy_run: $@\n";
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**InboxRetentionPolicyRunDto**](InboxRetentionPolicyRunDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **create_or_update_inbox_retention_policy_for_account**
> InboxRetentionPolicyDto create_or_update_inbox_retention_policy_for_account(create_inbox_retention_policy_for_account_options => $create_inbox_retention_policy_for_account_options)



Create inbox retention policy for your global account

### Example 
```perl
use Data::Dumper;
use MailSlurp::UserControllerApi;
my $api_instance = MailSlurp::UserControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $create_inbox_retention_policy_for_account_options = MailSlurp::Object::CreateInboxRetentionPolicyForAccountOptions->new(); # CreateInboxRetentionPolicyForAccountOptions | 

eval { 
    my $result = $api_instance->create_or_update_inbox_retention_policy_for_account(create_inbox_retention_policy_for_account_options => $create_inbox_retention_policy_for_account_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling UserControllerApi->create_or_update_inbox_retention_policy_for_account: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_inbox_retention_policy_for_account_options** | [**CreateInboxRetentionPolicyForAccountOptions**](CreateInboxRetentionPolicyForAccountOptions)|  | 

### Return type

[**InboxRetentionPolicyDto**](InboxRetentionPolicyDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **delete_inbox_retention_policy**
> EmptyResponseDto delete_inbox_retention_policy(policy_id => $policy_id)



Delete an inbox retention policy for your account

### Example 
```perl
use Data::Dumper;
use MailSlurp::UserControllerApi;
my $api_instance = MailSlurp::UserControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $policy_id = null; # string | 

eval { 
    my $result = $api_instance->delete_inbox_retention_policy(policy_id => $policy_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling UserControllerApi->delete_inbox_retention_policy: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **policy_id** | [**string**]()|  | 

### Return type

[**EmptyResponseDto**](EmptyResponseDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **delete_inbox_retention_policy_for_account**
> EmptyResponseDto delete_inbox_retention_policy_for_account()



Delete inbox retention policy for your global account

### Example 
```perl
use Data::Dumper;
use MailSlurp::UserControllerApi;
my $api_instance = MailSlurp::UserControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);


eval { 
    my $result = $api_instance->delete_inbox_retention_policy_for_account();
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling UserControllerApi->delete_inbox_retention_policy_for_account: $@\n";
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**EmptyResponseDto**](EmptyResponseDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_entity_automations**
> PageEntityAutomationItems get_entity_automations(page => $page, size => $size, sort => $sort, since => $since, before => $before, inbox_id => $inbox_id, phone_id => $phone_id, filter => $filter)



### Example 
```perl
use Data::Dumper;
use MailSlurp::UserControllerApi;
my $api_instance = MailSlurp::UserControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $page = 0; # int | Optional page index
my $size = 20; # int | Optional page size
my $sort = 'DESC'; # string | Optional createdAt sort direction ASC or DESC
my $since = DateTime->from_epoch(epoch => str2time('null')); # DateTime | Filter by created at after the given timestamp
my $before = DateTime->from_epoch(epoch => str2time('null')); # DateTime | Filter by created at before the given timestamp
my $inbox_id = null; # string | Optional inbox ID
my $phone_id = null; # string | Optional phone ID
my $filter = "filter_example"; # string | Optional automation type filter

eval { 
    my $result = $api_instance->get_entity_automations(page => $page, size => $size, sort => $sort, since => $since, before => $before, inbox_id => $inbox_id, phone_id => $phone_id, filter => $filter);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling UserControllerApi->get_entity_automations: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**| Optional page index | [optional] [default to 0]
 **size** | **int**| Optional page size | [optional] [default to 20]
 **sort** | **string**| Optional createdAt sort direction ASC or DESC | [optional] [default to &#39;DESC&#39;]
 **since** | **DateTime**| Filter by created at after the given timestamp | [optional] 
 **before** | **DateTime**| Filter by created at before the given timestamp | [optional] 
 **inbox_id** | [**string**]()| Optional inbox ID | [optional] 
 **phone_id** | [**string**]()| Optional phone ID | [optional] 
 **filter** | **string**| Optional automation type filter | [optional] 

### Return type

[**PageEntityAutomationItems**](PageEntityAutomationItems)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_entity_events**
> PageEntityEventItems get_entity_events(page => $page, size => $size, sort => $sort, since => $since, before => $before, inbox_id => $inbox_id, email_id => $email_id, phone_id => $phone_id, sms_id => $sms_id, attachment_id => $attachment_id, filter => $filter)



### Example 
```perl
use Data::Dumper;
use MailSlurp::UserControllerApi;
my $api_instance = MailSlurp::UserControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $page = 0; # int | Optional page index
my $size = 20; # int | Optional page size
my $sort = 'DESC'; # string | Optional createdAt sort direction ASC or DESC
my $since = DateTime->from_epoch(epoch => str2time('null')); # DateTime | Filter by created at after the given timestamp
my $before = DateTime->from_epoch(epoch => str2time('null')); # DateTime | Filter by created at before the given timestamp
my $inbox_id = null; # string | Optional inbox ID
my $email_id = null; # string | Optional email ID
my $phone_id = null; # string | Optional phone ID
my $sms_id = null; # string | Optional SMS ID
my $attachment_id = null; # string | Optional attachment ID
my $filter = "filter_example"; # string | Optional type filter

eval { 
    my $result = $api_instance->get_entity_events(page => $page, size => $size, sort => $sort, since => $since, before => $before, inbox_id => $inbox_id, email_id => $email_id, phone_id => $phone_id, sms_id => $sms_id, attachment_id => $attachment_id, filter => $filter);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling UserControllerApi->get_entity_events: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**| Optional page index | [optional] [default to 0]
 **size** | **int**| Optional page size | [optional] [default to 20]
 **sort** | **string**| Optional createdAt sort direction ASC or DESC | [optional] [default to &#39;DESC&#39;]
 **since** | **DateTime**| Filter by created at after the given timestamp | [optional] 
 **before** | **DateTime**| Filter by created at before the given timestamp | [optional] 
 **inbox_id** | [**string**]()| Optional inbox ID | [optional] 
 **email_id** | [**string**]()| Optional email ID | [optional] 
 **phone_id** | [**string**]()| Optional phone ID | [optional] 
 **sms_id** | [**string**]()| Optional SMS ID | [optional] 
 **attachment_id** | [**string**]()| Optional attachment ID | [optional] 
 **filter** | **string**| Optional type filter | [optional] 

### Return type

[**PageEntityEventItems**](PageEntityEventItems)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_entity_favorites**
> PageEntityFavouriteItems get_entity_favorites(page => $page, size => $size, sort => $sort, since => $since, before => $before, filter => $filter)



### Example 
```perl
use Data::Dumper;
use MailSlurp::UserControllerApi;
my $api_instance = MailSlurp::UserControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $page = 0; # int | Optional page index
my $size = 20; # int | Optional page size
my $sort = 'DESC'; # string | Optional createdAt sort direction ASC or DESC
my $since = DateTime->from_epoch(epoch => str2time('null')); # DateTime | Filter by created at after the given timestamp
my $before = DateTime->from_epoch(epoch => str2time('null')); # DateTime | Filter by created at before the given timestamp
my $filter = "filter_example"; # string | Optional type filter

eval { 
    my $result = $api_instance->get_entity_favorites(page => $page, size => $size, sort => $sort, since => $since, before => $before, filter => $filter);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling UserControllerApi->get_entity_favorites: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**| Optional page index | [optional] [default to 0]
 **size** | **int**| Optional page size | [optional] [default to 20]
 **sort** | **string**| Optional createdAt sort direction ASC or DESC | [optional] [default to &#39;DESC&#39;]
 **since** | **DateTime**| Filter by created at after the given timestamp | [optional] 
 **before** | **DateTime**| Filter by created at before the given timestamp | [optional] 
 **filter** | **string**| Optional type filter | [optional] 

### Return type

[**PageEntityFavouriteItems**](PageEntityFavouriteItems)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_inbox_retention_policy**
> InboxRetentionPolicyDto get_inbox_retention_policy(policy_id => $policy_id)



Get an inbox retention policy for your account

### Example 
```perl
use Data::Dumper;
use MailSlurp::UserControllerApi;
my $api_instance = MailSlurp::UserControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $policy_id = null; # string | 

eval { 
    my $result = $api_instance->get_inbox_retention_policy(policy_id => $policy_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling UserControllerApi->get_inbox_retention_policy: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **policy_id** | [**string**]()|  | 

### Return type

[**InboxRetentionPolicyDto**](InboxRetentionPolicyDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_inbox_retention_policy_for_account**
> InboxRetentionPolicyOptionalDto get_inbox_retention_policy_for_account()



Get inbox retention policy for your global account

### Example 
```perl
use Data::Dumper;
use MailSlurp::UserControllerApi;
my $api_instance = MailSlurp::UserControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);


eval { 
    my $result = $api_instance->get_inbox_retention_policy_for_account();
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling UserControllerApi->get_inbox_retention_policy_for_account: $@\n";
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**InboxRetentionPolicyOptionalDto**](InboxRetentionPolicyOptionalDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_inbox_retention_policy_run**
> InboxRetentionPolicyRunDto get_inbox_retention_policy_run(run_id => $run_id)



Get a previously submitted inbox retention policy run for your account

### Example 
```perl
use Data::Dumper;
use MailSlurp::UserControllerApi;
my $api_instance = MailSlurp::UserControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $run_id = null; # string | 

eval { 
    my $result = $api_instance->get_inbox_retention_policy_run(run_id => $run_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling UserControllerApi->get_inbox_retention_policy_run: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **run_id** | [**string**]()|  | 

### Return type

[**InboxRetentionPolicyRunDto**](InboxRetentionPolicyRunDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_inbox_retention_policy_runs**
> PageInboxRetentionPolicyRunProjection get_inbox_retention_policy_runs(page => $page, size => $size, sort => $sort)



List recent inbox retention policy runs for your account

### Example 
```perl
use Data::Dumper;
use MailSlurp::UserControllerApi;
my $api_instance = MailSlurp::UserControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $page = 0; # int | Optional page index
my $size = 20; # int | Optional page size
my $sort = 'DESC'; # string | Optional createdAt sort direction ASC or DESC

eval { 
    my $result = $api_instance->get_inbox_retention_policy_runs(page => $page, size => $size, sort => $sort);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling UserControllerApi->get_inbox_retention_policy_runs: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**| Optional page index | [optional] [default to 0]
 **size** | **int**| Optional page size | [optional] [default to 20]
 **sort** | **string**| Optional createdAt sort direction ASC or DESC | [optional] [default to &#39;DESC&#39;]

### Return type

[**PageInboxRetentionPolicyRunProjection**](PageInboxRetentionPolicyRunProjection)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_json_property_as_string**
> string get_json_property_as_string(property => $property, json_node => $json_node)



Utility function to extract properties from JSON objects in language where this is cumbersome.

### Example 
```perl
use Data::Dumper;
use MailSlurp::UserControllerApi;
my $api_instance = MailSlurp::UserControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $property = "property_example"; # string | JSON property name or dot separated path selector such as `a.b.c`
my $json_node = MailSlurp::Object::JsonNode->new(); # JsonNode | 

eval { 
    my $result = $api_instance->get_json_property_as_string(property => $property, json_node => $json_node);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling UserControllerApi->get_json_property_as_string: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **property** | **string**| JSON property name or dot separated path selector such as &#x60;a.b.c&#x60; | 
 **json_node** | [**JsonNode**](JsonNode)|  | 

### Return type

**string**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_user_info**
> UserInfoDto get_user_info()



Get account information for your user

### Example 
```perl
use Data::Dumper;
use MailSlurp::UserControllerApi;
my $api_instance = MailSlurp::UserControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);


eval { 
    my $result = $api_instance->get_user_info();
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling UserControllerApi->get_user_info: $@\n";
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**UserInfoDto**](UserInfoDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_user_storage_insights**
> UserStorageInsightsDto get_user_storage_insights(limit => $limit)



Get retained storage usage insights for your account

### Example 
```perl
use Data::Dumper;
use MailSlurp::UserControllerApi;
my $api_instance = MailSlurp::UserControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $limit = 10; # int | Maximum number of inboxes and domains to return

eval { 
    my $result = $api_instance->get_user_storage_insights(limit => $limit);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling UserControllerApi->get_user_storage_insights: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **int**| Maximum number of inboxes and domains to return | [optional] [default to 10]

### Return type

[**UserStorageInsightsDto**](UserStorageInsightsDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **list_inbox_retention_policies**
> InboxRetentionPoliciesDto list_inbox_retention_policies()



List inbox retention policies for your account

### Example 
```perl
use Data::Dumper;
use MailSlurp::UserControllerApi;
my $api_instance = MailSlurp::UserControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);


eval { 
    my $result = $api_instance->list_inbox_retention_policies();
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling UserControllerApi->list_inbox_retention_policies: $@\n";
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**InboxRetentionPoliciesDto**](InboxRetentionPoliciesDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **update_inbox_retention_policy**
> InboxRetentionPolicyDto update_inbox_retention_policy(policy_id => $policy_id, update_inbox_retention_policy_options => $update_inbox_retention_policy_options)



Update an inbox retention policy for your account

### Example 
```perl
use Data::Dumper;
use MailSlurp::UserControllerApi;
my $api_instance = MailSlurp::UserControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $policy_id = null; # string | 
my $update_inbox_retention_policy_options = MailSlurp::Object::UpdateInboxRetentionPolicyOptions->new(); # UpdateInboxRetentionPolicyOptions | 

eval { 
    my $result = $api_instance->update_inbox_retention_policy(policy_id => $policy_id, update_inbox_retention_policy_options => $update_inbox_retention_policy_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling UserControllerApi->update_inbox_retention_policy: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **policy_id** | [**string**]()|  | 
 **update_inbox_retention_policy_options** | [**UpdateInboxRetentionPolicyOptions**](UpdateInboxRetentionPolicyOptions)|  | 

### Return type

[**InboxRetentionPolicyDto**](InboxRetentionPolicyDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)


# MailSlurp::SCIMApi

## Load the API package
```perl
use MailSlurp::Object::SCIMApi;
```

All URIs are relative to *https://api.mailslurp.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_group**](SCIMApi#create_group) | **POST** /scim/v2/{slug}/Groups | 
[**create_user**](SCIMApi#create_user) | **POST** /scim/v2/{slug}/Users | 
[**delete_group**](SCIMApi#delete_group) | **DELETE** /scim/v2/{slug}/Groups/{groupId} | 
[**delete_user**](SCIMApi#delete_user) | **DELETE** /scim/v2/{slug}/Users/{userId} | 
[**get_group**](SCIMApi#get_group) | **GET** /scim/v2/{slug}/Groups/{groupId} | 
[**get_resource_type**](SCIMApi#get_resource_type) | **GET** /scim/v2/{slug}/ResourceTypes/{resourceType} | 
[**get_resource_types**](SCIMApi#get_resource_types) | **GET** /scim/v2/{slug}/ResourceTypes | 
[**get_schema**](SCIMApi#get_schema) | **GET** /scim/v2/{slug}/Schemas/{schemaId} | 
[**get_schemas**](SCIMApi#get_schemas) | **GET** /scim/v2/{slug}/Schemas | 
[**get_service_provider_config**](SCIMApi#get_service_provider_config) | **GET** /scim/v2/{slug}/ServiceProviderConfig | 
[**get_user**](SCIMApi#get_user) | **GET** /scim/v2/{slug}/Users/{userId} | 
[**list_groups**](SCIMApi#list_groups) | **GET** /scim/v2/{slug}/Groups | 
[**list_users**](SCIMApi#list_users) | **GET** /scim/v2/{slug}/Users | 
[**patch_group**](SCIMApi#patch_group) | **PATCH** /scim/v2/{slug}/Groups/{groupId} | 
[**patch_user**](SCIMApi#patch_user) | **PATCH** /scim/v2/{slug}/Users/{userId} | 
[**replace_group**](SCIMApi#replace_group) | **PUT** /scim/v2/{slug}/Groups/{groupId} | 
[**replace_user**](SCIMApi#replace_user) | **PUT** /scim/v2/{slug}/Users/{userId} | 


# **create_group**
> object create_group(slug => $slug, scim_group_resource => $scim_group_resource)



### Example 
```perl
use Data::Dumper;
use MailSlurp::SCIMApi;
my $api_instance = MailSlurp::SCIMApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $slug = "slug_example"; # string | 
my $scim_group_resource = MailSlurp::Object::ScimGroupResource->new(); # ScimGroupResource | 

eval { 
    my $result = $api_instance->create_group(slug => $slug, scim_group_resource => $scim_group_resource);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling SCIMApi->create_group: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **slug** | **string**|  | 
 **scim_group_resource** | [**ScimGroupResource**](ScimGroupResource)|  | 

### Return type

**object**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/scim+json, application/json
 - **Accept**: application/scim+json

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **create_user**
> object create_user(slug => $slug, scim_user_resource => $scim_user_resource)



### Example 
```perl
use Data::Dumper;
use MailSlurp::SCIMApi;
my $api_instance = MailSlurp::SCIMApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $slug = "slug_example"; # string | 
my $scim_user_resource = MailSlurp::Object::ScimUserResource->new(); # ScimUserResource | 

eval { 
    my $result = $api_instance->create_user(slug => $slug, scim_user_resource => $scim_user_resource);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling SCIMApi->create_user: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **slug** | **string**|  | 
 **scim_user_resource** | [**ScimUserResource**](ScimUserResource)|  | 

### Return type

**object**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/scim+json, application/json
 - **Accept**: application/scim+json

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **delete_group**
> object delete_group(slug => $slug, group_id => $group_id)



### Example 
```perl
use Data::Dumper;
use MailSlurp::SCIMApi;
my $api_instance = MailSlurp::SCIMApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $slug = "slug_example"; # string | 
my $group_id = "group_id_example"; # string | 

eval { 
    my $result = $api_instance->delete_group(slug => $slug, group_id => $group_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling SCIMApi->delete_group: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **slug** | **string**|  | 
 **group_id** | **string**|  | 

### Return type

**object**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/scim+json

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **delete_user**
> object delete_user(slug => $slug, user_id => $user_id)



### Example 
```perl
use Data::Dumper;
use MailSlurp::SCIMApi;
my $api_instance = MailSlurp::SCIMApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $slug = "slug_example"; # string | 
my $user_id = "user_id_example"; # string | 

eval { 
    my $result = $api_instance->delete_user(slug => $slug, user_id => $user_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling SCIMApi->delete_user: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **slug** | **string**|  | 
 **user_id** | **string**|  | 

### Return type

**object**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/scim+json

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_group**
> object get_group(slug => $slug, group_id => $group_id)



### Example 
```perl
use Data::Dumper;
use MailSlurp::SCIMApi;
my $api_instance = MailSlurp::SCIMApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $slug = "slug_example"; # string | 
my $group_id = "group_id_example"; # string | 

eval { 
    my $result = $api_instance->get_group(slug => $slug, group_id => $group_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling SCIMApi->get_group: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **slug** | **string**|  | 
 **group_id** | **string**|  | 

### Return type

**object**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/scim+json

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_resource_type**
> object get_resource_type(slug => $slug, resource_type => $resource_type)



### Example 
```perl
use Data::Dumper;
use MailSlurp::SCIMApi;
my $api_instance = MailSlurp::SCIMApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $slug = "slug_example"; # string | 
my $resource_type = "resource_type_example"; # string | 

eval { 
    my $result = $api_instance->get_resource_type(slug => $slug, resource_type => $resource_type);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling SCIMApi->get_resource_type: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **slug** | **string**|  | 
 **resource_type** | **string**|  | 

### Return type

**object**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/scim+json

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_resource_types**
> object get_resource_types(slug => $slug)



### Example 
```perl
use Data::Dumper;
use MailSlurp::SCIMApi;
my $api_instance = MailSlurp::SCIMApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $slug = "slug_example"; # string | 

eval { 
    my $result = $api_instance->get_resource_types(slug => $slug);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling SCIMApi->get_resource_types: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **slug** | **string**|  | 

### Return type

**object**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/scim+json

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_schema**
> object get_schema(slug => $slug, schema_id => $schema_id)



### Example 
```perl
use Data::Dumper;
use MailSlurp::SCIMApi;
my $api_instance = MailSlurp::SCIMApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $slug = "slug_example"; # string | 
my $schema_id = "schema_id_example"; # string | 

eval { 
    my $result = $api_instance->get_schema(slug => $slug, schema_id => $schema_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling SCIMApi->get_schema: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **slug** | **string**|  | 
 **schema_id** | **string**|  | 

### Return type

**object**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/scim+json

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_schemas**
> object get_schemas(slug => $slug)



### Example 
```perl
use Data::Dumper;
use MailSlurp::SCIMApi;
my $api_instance = MailSlurp::SCIMApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $slug = "slug_example"; # string | 

eval { 
    my $result = $api_instance->get_schemas(slug => $slug);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling SCIMApi->get_schemas: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **slug** | **string**|  | 

### Return type

**object**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/scim+json

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_service_provider_config**
> object get_service_provider_config(slug => $slug)



### Example 
```perl
use Data::Dumper;
use MailSlurp::SCIMApi;
my $api_instance = MailSlurp::SCIMApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $slug = "slug_example"; # string | 

eval { 
    my $result = $api_instance->get_service_provider_config(slug => $slug);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling SCIMApi->get_service_provider_config: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **slug** | **string**|  | 

### Return type

**object**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/scim+json

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_user**
> object get_user(slug => $slug, user_id => $user_id)



### Example 
```perl
use Data::Dumper;
use MailSlurp::SCIMApi;
my $api_instance = MailSlurp::SCIMApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $slug = "slug_example"; # string | 
my $user_id = "user_id_example"; # string | 

eval { 
    my $result = $api_instance->get_user(slug => $slug, user_id => $user_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling SCIMApi->get_user: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **slug** | **string**|  | 
 **user_id** | **string**|  | 

### Return type

**object**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/scim+json

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **list_groups**
> object list_groups(slug => $slug, filter => $filter, start_index => $start_index, count => $count)



### Example 
```perl
use Data::Dumper;
use MailSlurp::SCIMApi;
my $api_instance = MailSlurp::SCIMApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $slug = "slug_example"; # string | 
my $filter = "filter_example"; # string | 
my $start_index = 56; # int | 
my $count = 56; # int | 

eval { 
    my $result = $api_instance->list_groups(slug => $slug, filter => $filter, start_index => $start_index, count => $count);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling SCIMApi->list_groups: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **slug** | **string**|  | 
 **filter** | **string**|  | [optional] 
 **start_index** | **int**|  | [optional] 
 **count** | **int**|  | [optional] 

### Return type

**object**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/scim+json

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **list_users**
> object list_users(slug => $slug, filter => $filter, start_index => $start_index, count => $count)



### Example 
```perl
use Data::Dumper;
use MailSlurp::SCIMApi;
my $api_instance = MailSlurp::SCIMApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $slug = "slug_example"; # string | 
my $filter = "filter_example"; # string | 
my $start_index = 56; # int | 
my $count = 56; # int | 

eval { 
    my $result = $api_instance->list_users(slug => $slug, filter => $filter, start_index => $start_index, count => $count);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling SCIMApi->list_users: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **slug** | **string**|  | 
 **filter** | **string**|  | [optional] 
 **start_index** | **int**|  | [optional] 
 **count** | **int**|  | [optional] 

### Return type

**object**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/scim+json

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **patch_group**
> object patch_group(slug => $slug, group_id => $group_id, scim_patch_request => $scim_patch_request)



### Example 
```perl
use Data::Dumper;
use MailSlurp::SCIMApi;
my $api_instance = MailSlurp::SCIMApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $slug = "slug_example"; # string | 
my $group_id = "group_id_example"; # string | 
my $scim_patch_request = MailSlurp::Object::ScimPatchRequest->new(); # ScimPatchRequest | 

eval { 
    my $result = $api_instance->patch_group(slug => $slug, group_id => $group_id, scim_patch_request => $scim_patch_request);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling SCIMApi->patch_group: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **slug** | **string**|  | 
 **group_id** | **string**|  | 
 **scim_patch_request** | [**ScimPatchRequest**](ScimPatchRequest)|  | 

### Return type

**object**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/scim+json, application/json
 - **Accept**: application/scim+json

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **patch_user**
> object patch_user(slug => $slug, user_id => $user_id, scim_patch_request => $scim_patch_request)



### Example 
```perl
use Data::Dumper;
use MailSlurp::SCIMApi;
my $api_instance = MailSlurp::SCIMApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $slug = "slug_example"; # string | 
my $user_id = "user_id_example"; # string | 
my $scim_patch_request = MailSlurp::Object::ScimPatchRequest->new(); # ScimPatchRequest | 

eval { 
    my $result = $api_instance->patch_user(slug => $slug, user_id => $user_id, scim_patch_request => $scim_patch_request);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling SCIMApi->patch_user: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **slug** | **string**|  | 
 **user_id** | **string**|  | 
 **scim_patch_request** | [**ScimPatchRequest**](ScimPatchRequest)|  | 

### Return type

**object**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/scim+json, application/json
 - **Accept**: application/scim+json

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **replace_group**
> object replace_group(slug => $slug, group_id => $group_id, scim_group_resource => $scim_group_resource)



### Example 
```perl
use Data::Dumper;
use MailSlurp::SCIMApi;
my $api_instance = MailSlurp::SCIMApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $slug = "slug_example"; # string | 
my $group_id = "group_id_example"; # string | 
my $scim_group_resource = MailSlurp::Object::ScimGroupResource->new(); # ScimGroupResource | 

eval { 
    my $result = $api_instance->replace_group(slug => $slug, group_id => $group_id, scim_group_resource => $scim_group_resource);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling SCIMApi->replace_group: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **slug** | **string**|  | 
 **group_id** | **string**|  | 
 **scim_group_resource** | [**ScimGroupResource**](ScimGroupResource)|  | 

### Return type

**object**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/scim+json, application/json
 - **Accept**: application/scim+json

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **replace_user**
> object replace_user(slug => $slug, user_id => $user_id, scim_user_resource => $scim_user_resource)



### Example 
```perl
use Data::Dumper;
use MailSlurp::SCIMApi;
my $api_instance = MailSlurp::SCIMApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $slug = "slug_example"; # string | 
my $user_id = "user_id_example"; # string | 
my $scim_user_resource = MailSlurp::Object::ScimUserResource->new(); # ScimUserResource | 

eval { 
    my $result = $api_instance->replace_user(slug => $slug, user_id => $user_id, scim_user_resource => $scim_user_resource);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling SCIMApi->replace_user: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **slug** | **string**|  | 
 **user_id** | **string**|  | 
 **scim_user_resource** | [**ScimUserResource**](ScimUserResource)|  | 

### Return type

**object**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/scim+json, application/json
 - **Accept**: application/scim+json

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)


# MailSlurp::ApiMcpOAuthControllerApi

## Load the API package
```perl
use MailSlurp::Object::ApiMcpOAuthControllerApi;
```

All URIs are relative to *https://api.mailslurp.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**authorization_server_metadata**](ApiMcpOAuthControllerApi#authorization_server_metadata) | **GET** /.well-known/oauth-authorization-server/mcp | 
[**authorization_server_metadata1**](ApiMcpOAuthControllerApi#authorization_server_metadata1) | **GET** /.well-known/oauth-authorization-server | 
[**authorize**](ApiMcpOAuthControllerApi#authorize) | **GET** /mcp/oauth/authorize | 
[**protected_resource_metadata**](ApiMcpOAuthControllerApi#protected_resource_metadata) | **GET** /.well-known/oauth-protected-resource/mcp | 
[**protected_resource_metadata1**](ApiMcpOAuthControllerApi#protected_resource_metadata1) | **GET** /.well-known/oauth-protected-resource | 
[**register**](ApiMcpOAuthControllerApi#register) | **POST** /mcp/oauth/register | 
[**token**](ApiMcpOAuthControllerApi#token) | **POST** /mcp/oauth/token | 


# **authorization_server_metadata**
> HASH[string,object] authorization_server_metadata()



### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiMcpOAuthControllerApi;
my $api_instance = MailSlurp::ApiMcpOAuthControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);


eval { 
    my $result = $api_instance->authorization_server_metadata();
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiMcpOAuthControllerApi->authorization_server_metadata: $@\n";
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**HASH[string,object]**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **authorization_server_metadata1**
> HASH[string,object] authorization_server_metadata1()



### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiMcpOAuthControllerApi;
my $api_instance = MailSlurp::ApiMcpOAuthControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);


eval { 
    my $result = $api_instance->authorization_server_metadata1();
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiMcpOAuthControllerApi->authorization_server_metadata1: $@\n";
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**HASH[string,object]**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **authorize**
> object authorize(client_id => $client_id, redirect_uri => $redirect_uri, response_type => $response_type, code_challenge => $code_challenge, code_challenge_method => $code_challenge_method, resource => $resource, scope => $scope, state => $state)



### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiMcpOAuthControllerApi;
my $api_instance = MailSlurp::ApiMcpOAuthControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $client_id = "client_id_example"; # string | 
my $redirect_uri = "redirect_uri_example"; # string | 
my $response_type = "response_type_example"; # string | 
my $code_challenge = "code_challenge_example"; # string | 
my $code_challenge_method = "code_challenge_method_example"; # string | 
my $resource = "resource_example"; # string | 
my $scope = "scope_example"; # string | 
my $state = "state_example"; # string | 

eval { 
    my $result = $api_instance->authorize(client_id => $client_id, redirect_uri => $redirect_uri, response_type => $response_type, code_challenge => $code_challenge, code_challenge_method => $code_challenge_method, resource => $resource, scope => $scope, state => $state);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiMcpOAuthControllerApi->authorize: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **client_id** | **string**|  | 
 **redirect_uri** | **string**|  | 
 **response_type** | **string**|  | 
 **code_challenge** | **string**|  | 
 **code_challenge_method** | **string**|  | 
 **resource** | **string**|  | 
 **scope** | **string**|  | [optional] 
 **state** | **string**|  | [optional] 

### Return type

**object**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **protected_resource_metadata**
> HASH[string,object] protected_resource_metadata()



### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiMcpOAuthControllerApi;
my $api_instance = MailSlurp::ApiMcpOAuthControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);


eval { 
    my $result = $api_instance->protected_resource_metadata();
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiMcpOAuthControllerApi->protected_resource_metadata: $@\n";
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**HASH[string,object]**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **protected_resource_metadata1**
> HASH[string,object] protected_resource_metadata1()



### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiMcpOAuthControllerApi;
my $api_instance = MailSlurp::ApiMcpOAuthControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);


eval { 
    my $result = $api_instance->protected_resource_metadata1();
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiMcpOAuthControllerApi->protected_resource_metadata1: $@\n";
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**HASH[string,object]**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **register**
> object register(mcp_o_auth_client_registration_options => $mcp_o_auth_client_registration_options)



### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiMcpOAuthControllerApi;
my $api_instance = MailSlurp::ApiMcpOAuthControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $mcp_o_auth_client_registration_options = MailSlurp::Object::McpOAuthClientRegistrationOptions->new(); # McpOAuthClientRegistrationOptions | 

eval { 
    my $result = $api_instance->register(mcp_o_auth_client_registration_options => $mcp_o_auth_client_registration_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiMcpOAuthControllerApi->register: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **mcp_o_auth_client_registration_options** | [**McpOAuthClientRegistrationOptions**](McpOAuthClientRegistrationOptions)|  | 

### Return type

**object**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **token**
> object token(grant_type => $grant_type, client_id => $client_id, resource => $resource, code => $code, redirect_uri => $redirect_uri, code_verifier => $code_verifier, refresh_token => $refresh_token)



### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiMcpOAuthControllerApi;
my $api_instance = MailSlurp::ApiMcpOAuthControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $grant_type = "grant_type_example"; # string | 
my $client_id = "client_id_example"; # string | 
my $resource = "resource_example"; # string | 
my $code = "code_example"; # string | 
my $redirect_uri = "redirect_uri_example"; # string | 
my $code_verifier = "code_verifier_example"; # string | 
my $refresh_token = "refresh_token_example"; # string | 

eval { 
    my $result = $api_instance->token(grant_type => $grant_type, client_id => $client_id, resource => $resource, code => $code, redirect_uri => $redirect_uri, code_verifier => $code_verifier, refresh_token => $refresh_token);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiMcpOAuthControllerApi->token: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **grant_type** | **string**|  | 
 **client_id** | **string**|  | 
 **resource** | **string**|  | 
 **code** | **string**|  | [optional] 
 **redirect_uri** | **string**|  | [optional] 
 **code_verifier** | **string**|  | [optional] 
 **refresh_token** | **string**|  | [optional] 

### Return type

**object**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/x-www-form-urlencoded
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)


# MailSlurp::AuthV2Api

## Load the API package
```perl
use MailSlurp::Object::AuthV2Api;
```

All URIs are relative to *https://api.mailslurp.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**auth_v2_account_switch**](AuthV2Api#auth_v2_account_switch) | **POST** /auth/v2/account/switch | Switch the account bound to an Auth v2 session
[**auth_v2_bootstrap**](AuthV2Api#auth_v2_bootstrap) | **POST** /auth/v2/bootstrap | Bootstrap an existing Auth v2 session
[**auth_v2_environment_switch**](AuthV2Api#auth_v2_environment_switch) | **POST** /auth/v2/environment/{targetUserId}/switch | Switch the environment bound to an Auth v2 session
[**auth_v2_logout**](AuthV2Api#auth_v2_logout) | **POST** /auth/v2/logout | Revoke an Auth v2 session
[**auth_v2_password_login**](AuthV2Api#auth_v2_password_login) | **POST** /auth/v2/password/login | Create an Auth v2 session using a password
[**auth_v2_provider_callback**](AuthV2Api#auth_v2_provider_callback) | **GET** /auth/v2/callback/{providerKind} | Redeem a staging provider handoff and continue to the app
[**email_callback**](AuthV2Api#email_callback) | **GET** /auth/v2/callback/email | 
[**email_callback_complete**](AuthV2Api#email_callback_complete) | **POST** /auth/v2/callback/email/complete | 
[**email_callback_continue**](AuthV2Api#email_callback_continue) | **GET** /auth/v2/callback/email/continue | 
[**email_callback_continue_script**](AuthV2Api#email_callback_continue_script) | **GET** /auth/v2/callback/email/continue.js | 
[**email_callback_head**](AuthV2Api#email_callback_head) | **HEAD** /auth/v2/callback/email | 


# **auth_v2_account_switch**
> AuthV2BootstrapDto auth_v2_account_switch(switch_account_options => $switch_account_options)

Switch the account bound to an Auth v2 session

### Example 
```perl
use Data::Dumper;
use MailSlurp::AuthV2Api;
my $api_instance = MailSlurp::AuthV2Api->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $switch_account_options = MailSlurp::Object::SwitchAccountOptions->new(); # SwitchAccountOptions | 

eval { 
    my $result = $api_instance->auth_v2_account_switch(switch_account_options => $switch_account_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AuthV2Api->auth_v2_account_switch: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **switch_account_options** | [**SwitchAccountOptions**](SwitchAccountOptions)|  | 

### Return type

[**AuthV2BootstrapDto**](AuthV2BootstrapDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **auth_v2_bootstrap**
> AuthV2BootstrapDto auth_v2_bootstrap(auth_v2_bootstrap_options => $auth_v2_bootstrap_options)

Bootstrap an existing Auth v2 session

### Example 
```perl
use Data::Dumper;
use MailSlurp::AuthV2Api;
my $api_instance = MailSlurp::AuthV2Api->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $auth_v2_bootstrap_options = MailSlurp::Object::AuthV2BootstrapOptions->new(); # AuthV2BootstrapOptions | 

eval { 
    my $result = $api_instance->auth_v2_bootstrap(auth_v2_bootstrap_options => $auth_v2_bootstrap_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AuthV2Api->auth_v2_bootstrap: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **auth_v2_bootstrap_options** | [**AuthV2BootstrapOptions**](AuthV2BootstrapOptions)|  | [optional] 

### Return type

[**AuthV2BootstrapDto**](AuthV2BootstrapDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **auth_v2_environment_switch**
> AuthV2BootstrapDto auth_v2_environment_switch(target_user_id => $target_user_id)

Switch the environment bound to an Auth v2 session

### Example 
```perl
use Data::Dumper;
use MailSlurp::AuthV2Api;
my $api_instance = MailSlurp::AuthV2Api->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $target_user_id = null; # string | 

eval { 
    my $result = $api_instance->auth_v2_environment_switch(target_user_id => $target_user_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AuthV2Api->auth_v2_environment_switch: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **target_user_id** | [**string**]()|  | 

### Return type

[**AuthV2BootstrapDto**](AuthV2BootstrapDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **auth_v2_logout**
> auth_v2_logout()

Revoke an Auth v2 session

### Example 
```perl
use Data::Dumper;
use MailSlurp::AuthV2Api;
my $api_instance = MailSlurp::AuthV2Api->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);


eval { 
    $api_instance->auth_v2_logout();
};
if ($@) {
    warn "Exception when calling AuthV2Api->auth_v2_logout: $@\n";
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

# **auth_v2_password_login**
> AuthV2BootstrapDto auth_v2_password_login(auth_v2_password_login_options => $auth_v2_password_login_options)

Create an Auth v2 session using a password

### Example 
```perl
use Data::Dumper;
use MailSlurp::AuthV2Api;
my $api_instance = MailSlurp::AuthV2Api->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $auth_v2_password_login_options = MailSlurp::Object::AuthV2PasswordLoginOptions->new(); # AuthV2PasswordLoginOptions | 

eval { 
    my $result = $api_instance->auth_v2_password_login(auth_v2_password_login_options => $auth_v2_password_login_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AuthV2Api->auth_v2_password_login: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **auth_v2_password_login_options** | [**AuthV2PasswordLoginOptions**](AuthV2PasswordLoginOptions)|  | 

### Return type

[**AuthV2BootstrapDto**](AuthV2BootstrapDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **auth_v2_provider_callback**
> auth_v2_provider_callback(provider_kind => $provider_kind, code => $code)

Redeem a staging provider handoff and continue to the app

### Example 
```perl
use Data::Dumper;
use MailSlurp::AuthV2Api;
my $api_instance = MailSlurp::AuthV2Api->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $provider_kind = "provider_kind_example"; # string | 
my $code = "code_example"; # string | 

eval { 
    $api_instance->auth_v2_provider_callback(provider_kind => $provider_kind, code => $code);
};
if ($@) {
    warn "Exception when calling AuthV2Api->auth_v2_provider_callback: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **provider_kind** | **string**|  | 
 **code** | **string**|  | [optional] 

### Return type

void (empty response body)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **email_callback**
> email_callback(code => $code)



### Example 
```perl
use Data::Dumper;
use MailSlurp::AuthV2Api;
my $api_instance = MailSlurp::AuthV2Api->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $code = "code_example"; # string | 

eval { 
    $api_instance->email_callback(code => $code);
};
if ($@) {
    warn "Exception when calling AuthV2Api->email_callback: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **code** | **string**|  | [optional] 

### Return type

void (empty response body)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **email_callback_complete**
> email_callback_complete(attempt => $attempt)



### Example 
```perl
use Data::Dumper;
use MailSlurp::AuthV2Api;
my $api_instance = MailSlurp::AuthV2Api->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $attempt = "attempt_example"; # string | 

eval { 
    $api_instance->email_callback_complete(attempt => $attempt);
};
if ($@) {
    warn "Exception when calling AuthV2Api->email_callback_complete: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **attempt** | **string**|  | [optional] 

### Return type

void (empty response body)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/x-www-form-urlencoded
 - **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **email_callback_continue**
> string email_callback_continue(attempt => $attempt)



### Example 
```perl
use Data::Dumper;
use MailSlurp::AuthV2Api;
my $api_instance = MailSlurp::AuthV2Api->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $attempt = "attempt_example"; # string | 

eval { 
    my $result = $api_instance->email_callback_continue(attempt => $attempt);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AuthV2Api->email_callback_continue: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **attempt** | **string**|  | [optional] 

### Return type

**string**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/html;charset=UTF-8

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **email_callback_continue_script**
> string email_callback_continue_script()



### Example 
```perl
use Data::Dumper;
use MailSlurp::AuthV2Api;
my $api_instance = MailSlurp::AuthV2Api->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);


eval { 
    my $result = $api_instance->email_callback_continue_script();
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling AuthV2Api->email_callback_continue_script: $@\n";
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**string**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/javascript;charset=UTF-8

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **email_callback_head**
> email_callback_head()



### Example 
```perl
use Data::Dumper;
use MailSlurp::AuthV2Api;
my $api_instance = MailSlurp::AuthV2Api->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);


eval { 
    $api_instance->email_callback_head();
};
if ($@) {
    warn "Exception when calling AuthV2Api->email_callback_head: $@\n";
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


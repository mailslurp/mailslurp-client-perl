# MailSlurp::ApiFreeInboxControllerApi

## Load the API package
```perl
use MailSlurp::Object::ApiFreeInboxControllerApi;
```

All URIs are relative to *https://api.mailslurp.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create**](ApiFreeInboxControllerApi#create) | **POST** /tools/free-inbox | 
[**delete**](ApiFreeInboxControllerApi#delete) | **DELETE** /tools/free-inbox/{id} | 
[**read**](ApiFreeInboxControllerApi#read) | **GET** /tools/free-inbox/{id} | 


# **create**
> CreatedFreeInboxDto create(create_free_inbox_options => $create_free_inbox_options)



### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiFreeInboxControllerApi;
my $api_instance = MailSlurp::ApiFreeInboxControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $create_free_inbox_options = MailSlurp::Object::CreateFreeInboxOptions->new(); # CreateFreeInboxOptions | 

eval { 
    my $result = $api_instance->create(create_free_inbox_options => $create_free_inbox_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiFreeInboxControllerApi->create: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_free_inbox_options** | [**CreateFreeInboxOptions**](CreateFreeInboxOptions)|  | 

### Return type

[**CreatedFreeInboxDto**](CreatedFreeInboxDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **delete**
> delete(id => $id, x_free_inbox_token => $x_free_inbox_token)



### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiFreeInboxControllerApi;
my $api_instance = MailSlurp::ApiFreeInboxControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $id = "id_example"; # string | 
my $x_free_inbox_token = "x_free_inbox_token_example"; # string | 

eval { 
    $api_instance->delete(id => $id, x_free_inbox_token => $x_free_inbox_token);
};
if ($@) {
    warn "Exception when calling ApiFreeInboxControllerApi->delete: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  | 
 **x_free_inbox_token** | **string**|  | 

### Return type

void (empty response body)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **read**
> FreeInboxDto read(id => $id, x_free_inbox_token => $x_free_inbox_token)



### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiFreeInboxControllerApi;
my $api_instance = MailSlurp::ApiFreeInboxControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $id = "id_example"; # string | 
my $x_free_inbox_token = "x_free_inbox_token_example"; # string | 

eval { 
    my $result = $api_instance->read(id => $id, x_free_inbox_token => $x_free_inbox_token);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiFreeInboxControllerApi->read: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  | 
 **x_free_inbox_token** | **string**|  | 

### Return type

[**FreeInboxDto**](FreeInboxDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)


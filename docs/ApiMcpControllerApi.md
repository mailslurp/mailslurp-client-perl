# MailSlurp::ApiMcpControllerApi

## Load the API package
```perl
use MailSlurp::Object::ApiMcpControllerApi;
```

All URIs are relative to *https://api.mailslurp.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**post**](ApiMcpControllerApi#post) | **POST** /mcp | 


# **post**
> string post(body => $body)



### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiMcpControllerApi;
my $api_instance = MailSlurp::ApiMcpControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $body = MailSlurp::Object::string->new(); # string | 

eval { 
    my $result = $api_instance->post(body => $body);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiMcpControllerApi->post: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | **string**|  | 

### Return type

**string**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)


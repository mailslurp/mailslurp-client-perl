# MailSlurp::MessageMimeControllerApi

## Load the API package
```perl
use MailSlurp::Object::MessageMimeControllerApi;
```

All URIs are relative to *https://api.mailslurp.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_email_mime**](MessageMimeControllerApi#get_email_mime) | **GET** /emails/{emailId}/mime | Inspect MIME parts and recorded envelope for a received email
[**get_email_mime_part**](MessageMimeControllerApi#get_email_mime_part) | **GET** /emails/{emailId}/mime/parts/{partIndex} | Download a decoded MIME part of a received email
[**get_email_original**](MessageMimeControllerApi#get_email_original) | **GET** /emails/{emailId}/mime/original | Download the original EML bytes of a received email
[**get_sent_email_mime**](MessageMimeControllerApi#get_sent_email_mime) | **GET** /sent/{emailId}/mime | Inspect MIME parts and recorded envelope for a sent or captured submission with a preserved original
[**get_sent_email_mime_part**](MessageMimeControllerApi#get_sent_email_mime_part) | **GET** /sent/{emailId}/mime/parts/{partIndex} | Download a decoded MIME part of a sent or captured submission with a preserved original
[**get_sent_email_original**](MessageMimeControllerApi#get_sent_email_original) | **GET** /sent/{emailId}/mime/original | Download the original EML bytes of a sent or captured submission with a preserved original


# **get_email_mime**
> MessageMime get_email_mime(email_id => $email_id)

Inspect MIME parts and recorded envelope for a received email

### Example 
```perl
use Data::Dumper;
use MailSlurp::MessageMimeControllerApi;
my $api_instance = MailSlurp::MessageMimeControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | 

eval { 
    my $result = $api_instance->get_email_mime(email_id => $email_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling MessageMimeControllerApi->get_email_mime: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()|  | 

### Return type

[**MessageMime**](MessageMime)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_email_mime_part**
> string get_email_mime_part(email_id => $email_id, part_index => $part_index)

Download a decoded MIME part of a received email

### Example 
```perl
use Data::Dumper;
use MailSlurp::MessageMimeControllerApi;
my $api_instance = MailSlurp::MessageMimeControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | 
my $part_index = 56; # int | 

eval { 
    my $result = $api_instance->get_email_mime_part(email_id => $email_id, part_index => $part_index);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling MessageMimeControllerApi->get_email_mime_part: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()|  | 
 **part_index** | **int**|  | 

### Return type

**string**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/octet-stream

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_email_original**
> string get_email_original(email_id => $email_id)

Download the original EML bytes of a received email

### Example 
```perl
use Data::Dumper;
use MailSlurp::MessageMimeControllerApi;
my $api_instance = MailSlurp::MessageMimeControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | 

eval { 
    my $result = $api_instance->get_email_original(email_id => $email_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling MessageMimeControllerApi->get_email_original: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()|  | 

### Return type

**string**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/octet-stream

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_sent_email_mime**
> MessageMime get_sent_email_mime(email_id => $email_id)

Inspect MIME parts and recorded envelope for a sent or captured submission with a preserved original

### Example 
```perl
use Data::Dumper;
use MailSlurp::MessageMimeControllerApi;
my $api_instance = MailSlurp::MessageMimeControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | 

eval { 
    my $result = $api_instance->get_sent_email_mime(email_id => $email_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling MessageMimeControllerApi->get_sent_email_mime: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()|  | 

### Return type

[**MessageMime**](MessageMime)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_sent_email_mime_part**
> string get_sent_email_mime_part(email_id => $email_id, part_index => $part_index)

Download a decoded MIME part of a sent or captured submission with a preserved original

### Example 
```perl
use Data::Dumper;
use MailSlurp::MessageMimeControllerApi;
my $api_instance = MailSlurp::MessageMimeControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | 
my $part_index = 56; # int | 

eval { 
    my $result = $api_instance->get_sent_email_mime_part(email_id => $email_id, part_index => $part_index);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling MessageMimeControllerApi->get_sent_email_mime_part: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()|  | 
 **part_index** | **int**|  | 

### Return type

**string**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/octet-stream

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_sent_email_original**
> string get_sent_email_original(email_id => $email_id)

Download the original EML bytes of a sent or captured submission with a preserved original

### Example 
```perl
use Data::Dumper;
use MailSlurp::MessageMimeControllerApi;
my $api_instance = MailSlurp::MessageMimeControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | 

eval { 
    my $result = $api_instance->get_sent_email_original(email_id => $email_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling MessageMimeControllerApi->get_sent_email_original: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()|  | 

### Return type

**string**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/octet-stream

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)


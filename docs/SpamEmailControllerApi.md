# MailSlurp::SpamEmailControllerApi

## Load the API package
```perl
use MailSlurp::Object::SpamEmailControllerApi;
```

All URIs are relative to *https://api.mailslurp.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_all_spam_emails**](SpamEmailControllerApi#get_all_spam_emails) | **GET** /spam-emails | Get blocked inbound spam email records in paginated format


# **get_all_spam_emails**
> PageSpamEmailProjection get_all_spam_emails(page => $page, size => $size, sort => $sort, since => $since, before => $before, inbox_id => $inbox_id)

Get blocked inbound spam email records in paginated format

### Example 
```perl
use Data::Dumper;
use MailSlurp::SpamEmailControllerApi;
my $api_instance = MailSlurp::SpamEmailControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $page = 0; # int | Optional page index in list pagination
my $size = 20; # int | Optional page size in list pagination
my $sort = 'ASC'; # string | Optional createdAt sort direction ASC or DESC
my $since = DateTime->from_epoch(epoch => str2time('null')); # DateTime | Filter by created at after the given timestamp
my $before = DateTime->from_epoch(epoch => str2time('null')); # DateTime | Filter by created at before the given timestamp
my $inbox_id = null; # string | Optional inbox ID filter

eval { 
    my $result = $api_instance->get_all_spam_emails(page => $page, size => $size, sort => $sort, since => $since, before => $before, inbox_id => $inbox_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling SpamEmailControllerApi->get_all_spam_emails: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**| Optional page index in list pagination | [optional] [default to 0]
 **size** | **int**| Optional page size in list pagination | [optional] [default to 20]
 **sort** | **string**| Optional createdAt sort direction ASC or DESC | [optional] [default to &#39;ASC&#39;]
 **since** | **DateTime**| Filter by created at after the given timestamp | [optional] 
 **before** | **DateTime**| Filter by created at before the given timestamp | [optional] 
 **inbox_id** | [**string**]()| Optional inbox ID filter | [optional] 

### Return type

[**PageSpamEmailProjection**](PageSpamEmailProjection)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)


# MailSlurp::EmailVerificationControllerApi

## Load the API package
```perl
use MailSlurp::Object::EmailVerificationControllerApi;
```

All URIs are relative to *https://api.mailslurp.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**check_email_domain_reputation**](EmailVerificationControllerApi#check_email_domain_reputation) | **POST** /email-verification/domain-reputation | Check email/domain reputation signals including configured DNS blacklists.
[**delete_all_validation_requests**](EmailVerificationControllerApi#delete_all_validation_requests) | **DELETE** /email-verification | Delete all validation requests
[**delete_validation_request**](EmailVerificationControllerApi#delete_validation_request) | **DELETE** /email-verification/{id} | Delete a validation record
[**get_email_intelligence**](EmailVerificationControllerApi#get_email_intelligence) | **POST** /email-verification/intelligence | Get intelligence score and breakdown for email/domain targets. Per unit billing for non-cached evaluations.
[**get_validation_requests**](EmailVerificationControllerApi#get_validation_requests) | **GET** /email-verification/validation-requests | Validate a list of email addresses. Per unit billing. See your plan for pricing.
[**validate_email_address_list**](EmailVerificationControllerApi#validate_email_address_list) | **POST** /email-verification/email-address-list | Validate a list of email addresses. Per unit billing. See your plan for pricing.


# **check_email_domain_reputation**
> EmailDomainReputationResult check_email_domain_reputation(email_domain_reputation_options => $email_domain_reputation_options)

Check email/domain reputation signals including configured DNS blacklists.

Run reputation-oriented checks for an email address, domain, IP address, or MX host. This is separate from address validation.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailVerificationControllerApi;
my $api_instance = MailSlurp::EmailVerificationControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_domain_reputation_options = MailSlurp::Object::EmailDomainReputationOptions->new(); # EmailDomainReputationOptions | 

eval { 
    my $result = $api_instance->check_email_domain_reputation(email_domain_reputation_options => $email_domain_reputation_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailVerificationControllerApi->check_email_domain_reputation: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_domain_reputation_options** | [**EmailDomainReputationOptions**](EmailDomainReputationOptions)|  | 

### Return type

[**EmailDomainReputationResult**](EmailDomainReputationResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **delete_all_validation_requests**
> delete_all_validation_requests()

Delete all validation requests

Remove validation requests

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailVerificationControllerApi;
my $api_instance = MailSlurp::EmailVerificationControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);


eval { 
    $api_instance->delete_all_validation_requests();
};
if ($@) {
    warn "Exception when calling EmailVerificationControllerApi->delete_all_validation_requests: $@\n";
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

# **delete_validation_request**
> delete_validation_request(id => $id)

Delete a validation record

Delete a validation record

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailVerificationControllerApi;
my $api_instance = MailSlurp::EmailVerificationControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $id = null; # string | 

eval { 
    $api_instance->delete_validation_request(id => $id);
};
if ($@) {
    warn "Exception when calling EmailVerificationControllerApi->delete_validation_request: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | [**string**]()|  | 

### Return type

void (empty response body)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_email_intelligence**
> EmailIntelligenceListResult get_email_intelligence(email_intelligence_options => $email_intelligence_options)

Get intelligence score and breakdown for email/domain targets. Per unit billing for non-cached evaluations.

Run email intelligence scoring for one or more email addresses or domains. Submitting a single target in the list supports one-off checks.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailVerificationControllerApi;
my $api_instance = MailSlurp::EmailVerificationControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_intelligence_options = MailSlurp::Object::EmailIntelligenceOptions->new(); # EmailIntelligenceOptions | 

eval { 
    my $result = $api_instance->get_email_intelligence(email_intelligence_options => $email_intelligence_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailVerificationControllerApi->get_email_intelligence: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_intelligence_options** | [**EmailIntelligenceOptions**](EmailIntelligenceOptions)|  | 

### Return type

[**EmailIntelligenceListResult**](EmailIntelligenceListResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_validation_requests**
> PageEmailValidationRequest get_validation_requests(page => $page, size => $size, sort => $sort, search_filter => $search_filter, since => $since, before => $before, is_valid => $is_valid)

Validate a list of email addresses. Per unit billing. See your plan for pricing.

List email verification requests

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailVerificationControllerApi;
my $api_instance = MailSlurp::EmailVerificationControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $page = 0; # int | Optional page index in list pagination
my $size = 20; # int | Optional page size for paginated result list.
my $sort = 'DESC'; # string | Optional createdAt sort direction ASC or DESC
my $search_filter = "search_filter_example"; # string | Optional search filter
my $since = DateTime->from_epoch(epoch => str2time('null')); # DateTime | Filter by created at after the given timestamp
my $before = DateTime->from_epoch(epoch => str2time('null')); # DateTime | Filter by created at before the given timestamp
my $is_valid = null; # boolean | Filter where email is valid is true or false

eval { 
    my $result = $api_instance->get_validation_requests(page => $page, size => $size, sort => $sort, search_filter => $search_filter, since => $since, before => $before, is_valid => $is_valid);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailVerificationControllerApi->get_validation_requests: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**| Optional page index in list pagination | [optional] [default to 0]
 **size** | **int**| Optional page size for paginated result list. | [optional] [default to 20]
 **sort** | **string**| Optional createdAt sort direction ASC or DESC | [optional] [default to &#39;DESC&#39;]
 **search_filter** | **string**| Optional search filter | [optional] 
 **since** | **DateTime**| Filter by created at after the given timestamp | [optional] 
 **before** | **DateTime**| Filter by created at before the given timestamp | [optional] 
 **is_valid** | **boolean**| Filter where email is valid is true or false | [optional] 

### Return type

[**PageEmailValidationRequest**](PageEmailValidationRequest)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **validate_email_address_list**
> ValidateEmailAddressListResult validate_email_address_list(validate_email_address_list_options => $validate_email_address_list_options)

Validate a list of email addresses. Per unit billing. See your plan for pricing.

Verify a list of email addresses is valid and can be contacted.

### Example 
```perl
use Data::Dumper;
use MailSlurp::EmailVerificationControllerApi;
my $api_instance = MailSlurp::EmailVerificationControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $validate_email_address_list_options = MailSlurp::Object::ValidateEmailAddressListOptions->new(); # ValidateEmailAddressListOptions | 

eval { 
    my $result = $api_instance->validate_email_address_list(validate_email_address_list_options => $validate_email_address_list_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling EmailVerificationControllerApi->validate_email_address_list: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **validate_email_address_list_options** | [**ValidateEmailAddressListOptions**](ValidateEmailAddressListOptions)|  | 

### Return type

[**ValidateEmailAddressListResult**](ValidateEmailAddressListResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)


# MailSlurp::PhoneControllerApi

## Load the API package
```perl
use MailSlurp::Object::PhoneControllerApi;
```

All URIs are relative to *https://api.mailslurp.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**acquire_phone_pool_lease**](PhoneControllerApi#acquire_phone_pool_lease) | **POST** /phone/pools/{poolId}/leases | Acquire phone pool lease
[**add_all_phone_numbers_to_phone_pool**](PhoneControllerApi#add_all_phone_numbers_to_phone_pool) | **POST** /phone/pools/{poolId}/numbers/add-all | Add all phone numbers to phone pool
[**add_phone_number_tags**](PhoneControllerApi#add_phone_number_tags) | **POST** /phone/numbers/{phoneNumberId}/tags | Add phone number tags
[**add_phone_numbers_to_phone_pool**](PhoneControllerApi#add_phone_numbers_to_phone_pool) | **POST** /phone/pools/{poolId}/numbers | Add phone numbers to phone pool
[**create_emergency_address**](PhoneControllerApi#create_emergency_address) | **POST** /phone/emergency-addresses | Create an emergency address
[**create_phone_number**](PhoneControllerApi#create_phone_number) | **POST** /phone | Add phone number to your account. Only works if you have already added a plan and an initial phone number in your account and acknowledged the pricing and terms of service by enabling API phone creation.
[**create_phone_pool**](PhoneControllerApi#create_phone_pool) | **POST** /phone/pools | Create phone pool
[**create_phone_provisioning_job**](PhoneControllerApi#create_phone_provisioning_job) | **POST** /phone/provisioning/jobs | Create a phone provisioning job
[**delete_all_phone_number**](PhoneControllerApi#delete_all_phone_number) | **DELETE** /phone/numbers | Delete all phone numbers
[**delete_emergency_address**](PhoneControllerApi#delete_emergency_address) | **DELETE** /phone/emergency-addresses/{addressId} | Delete an emergency address
[**delete_phone_message_thread_items**](PhoneControllerApi#delete_phone_message_thread_items) | **DELETE** /phone/numbers/{phoneNumberId}/message-threads/{otherNumber} | Delete messages in a phone thread
[**delete_phone_number**](PhoneControllerApi#delete_phone_number) | **DELETE** /phone/numbers/{phoneNumberId} | Delete a phone number
[**delete_phone_pool**](PhoneControllerApi#delete_phone_pool) | **DELETE** /phone/pools/{poolId} | Delete phone pool
[**download_phone_number_media**](PhoneControllerApi#download_phone_number_media) | **GET** /phone/media/{mediaId}/bytes | 
[**download_phone_number_media_base64**](PhoneControllerApi#download_phone_number_media_base64) | **GET** /phone/media/{mediaId}/base64 | 
[**export_phone_numbers_csv**](PhoneControllerApi#export_phone_numbers_csv) | **GET** /phone/numbers/csv | Export phone numbers CSV
[**find_first_phone_number**](PhoneControllerApi#find_first_phone_number) | **GET** /phone/numbers/first | Find the first matching phone number
[**get_all_phone_message_threads**](PhoneControllerApi#get_all_phone_message_threads) | **GET** /phone/numbers/message-threads | Get the latest messages for all phones
[**get_all_phone_number_releases**](PhoneControllerApi#get_all_phone_number_releases) | **GET** /phone/releases | Get all phone number releases
[**get_consent_status**](PhoneControllerApi#get_consent_status) | **GET** /phone/consent | Get consent status
[**get_emergency_address**](PhoneControllerApi#get_emergency_address) | **GET** /phone/emergency-addresses/{addressId} | Get an emergency address
[**get_emergency_addresses**](PhoneControllerApi#get_emergency_addresses) | **GET** /phone/emergency-addresses | Get emergency addresses
[**get_or_create_phone_pool**](PhoneControllerApi#get_or_create_phone_pool) | **POST** /phone/pools/get-or-create | Get or create phone pool
[**get_phone_message_thread_items**](PhoneControllerApi#get_phone_message_thread_items) | **GET** /phone/numbers/{phoneNumberId}/message-threads/{otherNumber} | Get messages in a phone thread
[**get_phone_message_threads**](PhoneControllerApi#get_phone_message_threads) | **GET** /phone/numbers/{phoneNumberId}/message-threads | Get the latest message preview for a thread
[**get_phone_number**](PhoneControllerApi#get_phone_number) | **GET** /phone/numbers/{phoneNumberId} | Get a phone number by ID
[**get_phone_number_by_name**](PhoneControllerApi#get_phone_number_by_name) | **GET** /phone/numbers/by-name | Get a phone number by name
[**get_phone_number_by_phone_number**](PhoneControllerApi#get_phone_number_by_phone_number) | **GET** /phone/numbers/by-phone-number | Get a phone number by phone number
[**get_phone_number_line_type_intelligence**](PhoneControllerApi#get_phone_number_line_type_intelligence) | **POST** /phone/validate/line-type-intelligence | Get line type intelligence for a phone number
[**get_phone_number_media**](PhoneControllerApi#get_phone_number_media) | **GET** /phone/{phoneNumberId}/media | 
[**get_phone_number_media1**](PhoneControllerApi#get_phone_number_media1) | **GET** /phone/media | 
[**get_phone_number_media_by_id**](PhoneControllerApi#get_phone_number_media_by_id) | **GET** /phone/media/{mediaId} | 
[**get_phone_number_release**](PhoneControllerApi#get_phone_number_release) | **GET** /phone/releases/{releaseId} | Get phone number release
[**get_phone_number_tags**](PhoneControllerApi#get_phone_number_tags) | **GET** /phone/numbers/{phoneNumberId}/tags | Get phone number tags
[**get_phone_numbers**](PhoneControllerApi#get_phone_numbers) | **GET** /phone/numbers | Get phone numbers
[**get_phone_plans**](PhoneControllerApi#get_phone_plans) | **GET** /phone/plans | Get phone plans
[**get_phone_plans_availability**](PhoneControllerApi#get_phone_plans_availability) | **GET** /phone/plans/availability | Get phone plans availability
[**get_phone_pool**](PhoneControllerApi#get_phone_pool) | **GET** /phone/pools/{poolId} | Get phone pool
[**get_phone_pool_by_name**](PhoneControllerApi#get_phone_pool_by_name) | **GET** /phone/pools/by-name | Get phone pool by name
[**get_phone_pools**](PhoneControllerApi#get_phone_pools) | **GET** /phone/pools | Get phone pools
[**get_phone_provisioning_capabilities**](PhoneControllerApi#get_phone_provisioning_capabilities) | **GET** /phone/provisioning/capabilities | Get phone provisioning capabilities
[**get_phone_provisioning_job**](PhoneControllerApi#get_phone_provisioning_job) | **GET** /phone/provisioning/jobs/{jobId} | Get phone provisioning job
[**get_phone_sms_prepaid_credit**](PhoneControllerApi#get_phone_sms_prepaid_credit) | **GET** /phone/sms-prepaid-credits/{creditId} | Get SMS prepaid credit
[**get_phone_sms_prepaid_credits**](PhoneControllerApi#get_phone_sms_prepaid_credits) | **GET** /phone/sms-prepaid-credits | Get SMS prepaid credits
[**get_phone_summary**](PhoneControllerApi#get_phone_summary) | **GET** /phone/summary | Get phone summary
[**get_phone_tags**](PhoneControllerApi#get_phone_tags) | **GET** /phone/tags | Get phone tags
[**get_sent_sms_by_phone_number**](PhoneControllerApi#get_sent_sms_by_phone_number) | **GET** /phone/numbers/{phoneNumberId}/sms-sent | List sent TXT messages for a phone number
[**get_sms_by_phone_number**](PhoneControllerApi#get_sms_by_phone_number) | **GET** /phone/numbers/{phoneNumberId}/sms | List SMS messages for a phone number
[**reassign_phone_number_release**](PhoneControllerApi#reassign_phone_number_release) | **GET** /phone/releases/{releaseId}/reassign | Reassign phone number release
[**release_phone_pool_lease**](PhoneControllerApi#release_phone_pool_lease) | **DELETE** /phone/pools/{poolId}/leases/{leaseId} | Release phone pool lease
[**remove_phone_number_from_phone_pool**](PhoneControllerApi#remove_phone_number_from_phone_pool) | **DELETE** /phone/pools/{poolId}/numbers/{phoneNumberId} | Remove phone number from phone pool
[**remove_phone_number_tags**](PhoneControllerApi#remove_phone_number_tags) | **DELETE** /phone/numbers/{phoneNumberId}/tags | Remove phone number tags
[**search_available_phone_numbers**](PhoneControllerApi#search_available_phone_numbers) | **POST** /phone/provisioning/search | Search available phone numbers
[**send_sms_from_phone_number**](PhoneControllerApi#send_sms_from_phone_number) | **POST** /phone/numbers/{phoneNumberId}/sms | Send TXT message from a phone number
[**set_consent_status**](PhoneControllerApi#set_consent_status) | **POST** /phone/consent | Set consent status
[**set_phone_favourited**](PhoneControllerApi#set_phone_favourited) | **PUT** /phone/numbers/{phoneNumberId}/favourite | Set phone favourited state
[**set_phone_number_tags**](PhoneControllerApi#set_phone_number_tags) | **PUT** /phone/numbers/{phoneNumberId}/tags | Set phone number tags
[**test_phone_number_send_sms**](PhoneControllerApi#test_phone_number_send_sms) | **POST** /phone/numbers/{phoneNumberId}/test | Test sending an SMS to a number
[**update_phone_number**](PhoneControllerApi#update_phone_number) | **PUT** /phone/numbers/{phoneNumberId} | Update a phone number
[**update_phone_pool**](PhoneControllerApi#update_phone_pool) | **PUT** /phone/pools/{poolId} | Update phone pool
[**validate_phone_number**](PhoneControllerApi#validate_phone_number) | **POST** /phone/validate | Verify validity of a phone number


# **acquire_phone_pool_lease**
> PhonePoolLeaseDto acquire_phone_pool_lease(pool_id => $pool_id, acquire_phone_pool_lease_options => $acquire_phone_pool_lease_options)

Acquire phone pool lease

Acquire an available phone number from the pool and mark it leased

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $pool_id = null; # string | 
my $acquire_phone_pool_lease_options = MailSlurp::Object::AcquirePhonePoolLeaseOptions->new(); # AcquirePhonePoolLeaseOptions | 

eval { 
    my $result = $api_instance->acquire_phone_pool_lease(pool_id => $pool_id, acquire_phone_pool_lease_options => $acquire_phone_pool_lease_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->acquire_phone_pool_lease: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pool_id** | [**string**]()|  | 
 **acquire_phone_pool_lease_options** | [**AcquirePhonePoolLeaseOptions**](AcquirePhonePoolLeaseOptions)|  | 

### Return type

[**PhonePoolLeaseDto**](PhonePoolLeaseDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **add_all_phone_numbers_to_phone_pool**
> PhonePoolDetailDto add_all_phone_numbers_to_phone_pool(pool_id => $pool_id)

Add all phone numbers to phone pool

Add all active owned phone numbers to a pool

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $pool_id = null; # string | 

eval { 
    my $result = $api_instance->add_all_phone_numbers_to_phone_pool(pool_id => $pool_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->add_all_phone_numbers_to_phone_pool: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pool_id** | [**string**]()|  | 

### Return type

[**PhonePoolDetailDto**](PhonePoolDetailDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **add_phone_number_tags**
> PhoneNumberDto add_phone_number_tags(phone_number_id => $phone_number_id, phone_number_tags_options => $phone_number_tags_options)

Add phone number tags

Add one or more tags to a phone number

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $phone_number_id = null; # string | 
my $phone_number_tags_options = MailSlurp::Object::PhoneNumberTagsOptions->new(); # PhoneNumberTagsOptions | 

eval { 
    my $result = $api_instance->add_phone_number_tags(phone_number_id => $phone_number_id, phone_number_tags_options => $phone_number_tags_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->add_phone_number_tags: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **phone_number_id** | [**string**]()|  | 
 **phone_number_tags_options** | [**PhoneNumberTagsOptions**](PhoneNumberTagsOptions)|  | 

### Return type

[**PhoneNumberDto**](PhoneNumberDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **add_phone_numbers_to_phone_pool**
> PhonePoolDetailDto add_phone_numbers_to_phone_pool(pool_id => $pool_id, add_phone_pool_numbers_options => $add_phone_pool_numbers_options)

Add phone numbers to phone pool

Add one or more owned phone numbers to a pool

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $pool_id = null; # string | 
my $add_phone_pool_numbers_options = MailSlurp::Object::AddPhonePoolNumbersOptions->new(); # AddPhonePoolNumbersOptions | 

eval { 
    my $result = $api_instance->add_phone_numbers_to_phone_pool(pool_id => $pool_id, add_phone_pool_numbers_options => $add_phone_pool_numbers_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->add_phone_numbers_to_phone_pool: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pool_id** | [**string**]()|  | 
 **add_phone_pool_numbers_options** | [**AddPhonePoolNumbersOptions**](AddPhonePoolNumbersOptions)|  | 

### Return type

[**PhonePoolDetailDto**](PhonePoolDetailDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **create_emergency_address**
> EmergencyAddress create_emergency_address(create_emergency_address_options => $create_emergency_address_options)

Create an emergency address

Add an emergency address to a phone number

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $create_emergency_address_options = MailSlurp::Object::CreateEmergencyAddressOptions->new(); # CreateEmergencyAddressOptions | 

eval { 
    my $result = $api_instance->create_emergency_address(create_emergency_address_options => $create_emergency_address_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->create_emergency_address: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_emergency_address_options** | [**CreateEmergencyAddressOptions**](CreateEmergencyAddressOptions)|  | 

### Return type

[**EmergencyAddress**](EmergencyAddress)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **create_phone_number**
> PhoneNumberDto create_phone_number(create_phone_number_options => $create_phone_number_options)

Add phone number to your account. Only works if you have already added a plan and an initial phone number in your account and acknowledged the pricing and terms of service by enabling API phone creation.

Create a phone number. For accounts using prepaid API rentals, supply a UUID Idempotency-Key and X-Phone-Max-Amount in billing currency minor units. Retry the same request with the same key. A new key requests another purchase. Insufficient credit never triggers a card charge.

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $create_phone_number_options = MailSlurp::Object::CreatePhoneNumberOptions->new(); # CreatePhoneNumberOptions | 

eval { 
    my $result = $api_instance->create_phone_number(create_phone_number_options => $create_phone_number_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->create_phone_number: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_phone_number_options** | [**CreatePhoneNumberOptions**](CreatePhoneNumberOptions)|  | 

### Return type

[**PhoneNumberDto**](PhoneNumberDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **create_phone_pool**
> PhonePoolDetailDto create_phone_pool(create_phone_pool_options => $create_phone_pool_options)

Create phone pool

Create a reusable pool of phone numbers for coordinated leasing

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $create_phone_pool_options = MailSlurp::Object::CreatePhonePoolOptions->new(); # CreatePhonePoolOptions | 

eval { 
    my $result = $api_instance->create_phone_pool(create_phone_pool_options => $create_phone_pool_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->create_phone_pool: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_phone_pool_options** | [**CreatePhonePoolOptions**](CreatePhonePoolOptions)|  | 

### Return type

[**PhonePoolDetailDto**](PhonePoolDetailDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **create_phone_provisioning_job**
> PhoneProvisioningJobDto create_phone_provisioning_job(create_phone_provisioning_job_options => $create_phone_provisioning_job_options)

Create a phone provisioning job

Create an advanced phone provisioning job from shortlisted numbers

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $create_phone_provisioning_job_options = MailSlurp::Object::CreatePhoneProvisioningJobOptions->new(); # CreatePhoneProvisioningJobOptions | 

eval { 
    my $result = $api_instance->create_phone_provisioning_job(create_phone_provisioning_job_options => $create_phone_provisioning_job_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->create_phone_provisioning_job: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_phone_provisioning_job_options** | [**CreatePhoneProvisioningJobOptions**](CreatePhoneProvisioningJobOptions)|  | 

### Return type

[**PhoneProvisioningJobDto**](PhoneProvisioningJobDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **delete_all_phone_number**
> delete_all_phone_number()

Delete all phone numbers

Remove all phone number from account

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);


eval { 
    $api_instance->delete_all_phone_number();
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->delete_all_phone_number: $@\n";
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

# **delete_emergency_address**
> EmptyResponseDto delete_emergency_address(address_id => $address_id)

Delete an emergency address

Delete an emergency address

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $address_id = null; # string | 

eval { 
    my $result = $api_instance->delete_emergency_address(address_id => $address_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->delete_emergency_address: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **address_id** | [**string**]()|  | 

### Return type

[**EmptyResponseDto**](EmptyResponseDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **delete_phone_message_thread_items**
> EmptyResponseDto delete_phone_message_thread_items(phone_number_id => $phone_number_id, other_number => $other_number)

Delete messages in a phone thread

Delete all messages in an SMS thread

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $phone_number_id = null; # string | 
my $other_number = "other_number_example"; # string | 

eval { 
    my $result = $api_instance->delete_phone_message_thread_items(phone_number_id => $phone_number_id, other_number => $other_number);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->delete_phone_message_thread_items: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **phone_number_id** | [**string**]()|  | 
 **other_number** | **string**|  | 

### Return type

[**EmptyResponseDto**](EmptyResponseDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **delete_phone_number**
> delete_phone_number(phone_number_id => $phone_number_id)

Delete a phone number

Remove phone number from account

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $phone_number_id = null; # string | 

eval { 
    $api_instance->delete_phone_number(phone_number_id => $phone_number_id);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->delete_phone_number: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **phone_number_id** | [**string**]()|  | 

### Return type

void (empty response body)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **delete_phone_pool**
> delete_phone_pool(pool_id => $pool_id)

Delete phone pool

Delete a phone pool and release any active leases from that pool

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $pool_id = null; # string | 

eval { 
    $api_instance->delete_phone_pool(pool_id => $pool_id);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->delete_phone_pool: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pool_id** | [**string**]()|  | 

### Return type

void (empty response body)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **download_phone_number_media**
> download_phone_number_media(media_id => $media_id)



### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $media_id = null; # string | 

eval { 
    $api_instance->download_phone_number_media(media_id => $media_id);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->download_phone_number_media: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **media_id** | [**string**]()|  | 

### Return type

void (empty response body)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **download_phone_number_media_base64**
> download_phone_number_media_base64(media_id => $media_id)



### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $media_id = null; # string | 

eval { 
    $api_instance->download_phone_number_media_base64(media_id => $media_id);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->download_phone_number_media_base64: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **media_id** | [**string**]()|  | 

### Return type

void (empty response body)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **export_phone_numbers_csv**
> export_phone_numbers_csv()

Export phone numbers CSV

Download all active phone numbers for account as CSV

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);


eval { 
    $api_instance->export_phone_numbers_csv();
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->export_phone_numbers_csv: $@\n";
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

# **find_first_phone_number**
> OptionalPhoneNumberDto find_first_phone_number(phone_country => $phone_country, phone_variant => $phone_variant, line_type => $line_type, provider_label => $provider_label, tag => $tag, exclude_leased => $exclude_leased)

Find the first matching phone number

Get the oldest phone number in your account that matches the optional filters. Instead of a 404, the result has present=false when no phone number matches. Set excludeLeased to skip phone numbers that hold an active phone pool lease.

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $phone_country = "phone_country_example"; # string | Optional phone country
my $phone_variant = "phone_variant_example"; # string | Optional phone number variant such as LOCAL, MOBILE or TOLL_FREE
my $line_type = "line_type_example"; # string | Optional line type filter
my $provider_label = "provider_label_example"; # string | Optional provider label filter such as T1 or T2
my $tag = [("null")]; # ARRAY[string] | Optional tags to filter by. A phone must include all provided tags
my $exclude_leased = false; # boolean | Skip phone numbers that hold an active phone pool lease

eval { 
    my $result = $api_instance->find_first_phone_number(phone_country => $phone_country, phone_variant => $phone_variant, line_type => $line_type, provider_label => $provider_label, tag => $tag, exclude_leased => $exclude_leased);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->find_first_phone_number: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **phone_country** | **string**| Optional phone country | [optional] 
 **phone_variant** | **string**| Optional phone number variant such as LOCAL, MOBILE or TOLL_FREE | [optional] 
 **line_type** | **string**| Optional line type filter | [optional] 
 **provider_label** | **string**| Optional provider label filter such as T1 or T2 | [optional] 
 **tag** | [**ARRAY[string]**](string)| Optional tags to filter by. A phone must include all provided tags | [optional] 
 **exclude_leased** | **boolean**| Skip phone numbers that hold an active phone pool lease | [optional] [default to false]

### Return type

[**OptionalPhoneNumberDto**](OptionalPhoneNumberDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_all_phone_message_threads**
> PagePhoneMessageThreadProjection get_all_phone_message_threads(page => $page, size => $size)

Get the latest messages for all phones

List all message threads for all phones

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $page = 0; # int | 
my $size = 20; # int | 

eval { 
    my $result = $api_instance->get_all_phone_message_threads(page => $page, size => $size);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->get_all_phone_message_threads: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**|  | [optional] [default to 0]
 **size** | **int**|  | [optional] [default to 20]

### Return type

[**PagePhoneMessageThreadProjection**](PagePhoneMessageThreadProjection)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_all_phone_number_releases**
> PagePhoneNumberReleaseProjection get_all_phone_number_releases(page => $page, size => $size, sort => $sort)

Get all phone number releases

List released or deleted phone numbers

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $page = 0; # int | 
my $size = 20; # int | 
my $sort = 'DESC'; # string | Optional createdAt sort direction ASC or DESC

eval { 
    my $result = $api_instance->get_all_phone_number_releases(page => $page, size => $size, sort => $sort);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->get_all_phone_number_releases: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**|  | [optional] [default to 0]
 **size** | **int**|  | [optional] [default to 20]
 **sort** | **string**| Optional createdAt sort direction ASC or DESC | [optional] [default to &#39;DESC&#39;]

### Return type

[**PagePhoneNumberReleaseProjection**](PagePhoneNumberReleaseProjection)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_consent_status**
> ConsentStatusDto get_consent_status()

Get consent status

Get the status of phone usage consent

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);


eval { 
    my $result = $api_instance->get_consent_status();
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->get_consent_status: $@\n";
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**ConsentStatusDto**](ConsentStatusDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_emergency_address**
> EmergencyAddress get_emergency_address(address_id => $address_id)

Get an emergency address

Fetch an emergency address by ID

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $address_id = null; # string | 

eval { 
    my $result = $api_instance->get_emergency_address(address_id => $address_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->get_emergency_address: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **address_id** | [**string**]()|  | 

### Return type

[**EmergencyAddress**](EmergencyAddress)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_emergency_addresses**
> ARRAY[EmergencyAddressDto] get_emergency_addresses()

Get emergency addresses

List emergency addresses

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);


eval { 
    my $result = $api_instance->get_emergency_addresses();
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->get_emergency_addresses: $@\n";
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**ARRAY[EmergencyAddressDto]**](EmergencyAddressDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_or_create_phone_pool**
> PhonePoolDetailDto get_or_create_phone_pool(get_or_create_phone_pool_options => $get_or_create_phone_pool_options)

Get or create phone pool

Get a phone pool by name or create it if it does not exist

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $get_or_create_phone_pool_options = MailSlurp::Object::GetOrCreatePhonePoolOptions->new(); # GetOrCreatePhonePoolOptions | 

eval { 
    my $result = $api_instance->get_or_create_phone_pool(get_or_create_phone_pool_options => $get_or_create_phone_pool_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->get_or_create_phone_pool: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **get_or_create_phone_pool_options** | [**GetOrCreatePhonePoolOptions**](GetOrCreatePhonePoolOptions)|  | 

### Return type

[**PhonePoolDetailDto**](PhonePoolDetailDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_phone_message_thread_items**
> PagePhoneMessageThreadItemProjection get_phone_message_thread_items(phone_number_id => $phone_number_id, other_number => $other_number, page => $page, size => $size)

Get messages in a phone thread

List message thread messages for a phone message thread

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $phone_number_id = null; # string | 
my $other_number = "other_number_example"; # string | 
my $page = 0; # int | 
my $size = 20; # int | 

eval { 
    my $result = $api_instance->get_phone_message_thread_items(phone_number_id => $phone_number_id, other_number => $other_number, page => $page, size => $size);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->get_phone_message_thread_items: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **phone_number_id** | [**string**]()|  | 
 **other_number** | **string**|  | 
 **page** | **int**|  | [optional] [default to 0]
 **size** | **int**|  | [optional] [default to 20]

### Return type

[**PagePhoneMessageThreadItemProjection**](PagePhoneMessageThreadItemProjection)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_phone_message_threads**
> PagePhoneMessageThreadProjection get_phone_message_threads(phone_number_id => $phone_number_id, page => $page, size => $size)

Get the latest message preview for a thread

List message threads for a phone

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $phone_number_id = null; # string | 
my $page = 0; # int | 
my $size = 20; # int | 

eval { 
    my $result = $api_instance->get_phone_message_threads(phone_number_id => $phone_number_id, page => $page, size => $size);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->get_phone_message_threads: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **phone_number_id** | [**string**]()|  | 
 **page** | **int**|  | [optional] [default to 0]
 **size** | **int**|  | [optional] [default to 20]

### Return type

[**PagePhoneMessageThreadProjection**](PagePhoneMessageThreadProjection)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_phone_number**
> PhoneNumberDto get_phone_number(phone_number_id => $phone_number_id)

Get a phone number by ID

Get a phone number by ID

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $phone_number_id = null; # string | 

eval { 
    my $result = $api_instance->get_phone_number(phone_number_id => $phone_number_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->get_phone_number: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **phone_number_id** | [**string**]()|  | 

### Return type

[**PhoneNumberDto**](PhoneNumberDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_phone_number_by_name**
> PhoneNumberDto get_phone_number_by_name(name => $name)

Get a phone number by name

Get a phone number by name

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $name = "name_example"; # string | 

eval { 
    my $result = $api_instance->get_phone_number_by_name(name => $name);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->get_phone_number_by_name: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **string**|  | 

### Return type

[**PhoneNumberDto**](PhoneNumberDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_phone_number_by_phone_number**
> PhoneNumberDto get_phone_number_by_phone_number(phone_number => $phone_number)

Get a phone number by phone number

Get a phone number by phone number

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $phone_number = "phone_number_example"; # string | 

eval { 
    my $result = $api_instance->get_phone_number_by_phone_number(phone_number => $phone_number);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->get_phone_number_by_phone_number: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **phone_number** | **string**|  | 

### Return type

[**PhoneNumberDto**](PhoneNumberDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_phone_number_line_type_intelligence**
> PhoneNumberLineTypeLookupDto get_phone_number_line_type_intelligence(validate_phone_number_options => $validate_phone_number_options)

Get line type intelligence for a phone number

Lookup line type intelligence for a phone number

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $validate_phone_number_options = MailSlurp::Object::ValidatePhoneNumberOptions->new(); # ValidatePhoneNumberOptions | 

eval { 
    my $result = $api_instance->get_phone_number_line_type_intelligence(validate_phone_number_options => $validate_phone_number_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->get_phone_number_line_type_intelligence: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **validate_phone_number_options** | [**ValidatePhoneNumberOptions**](ValidatePhoneNumberOptions)|  | 

### Return type

[**PhoneNumberLineTypeLookupDto**](PhoneNumberLineTypeLookupDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_phone_number_media**
> PageSmsMessageMedia get_phone_number_media(phone_number_id => $phone_number_id, page => $page, size => $size, sort => $sort, since => $since, before => $before, search => $search)



### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $phone_number_id = null; # string | 
my $page = 0; # int | Optional page index in SMS media list pagination
my $size = 20; # int | Optional page size in SMS media list pagination. Maximum size is 100. Use page index and sort to page through larger results
my $sort = 'ASC'; # string | Optional createdAt sort direction ASC or DESC
my $since = DateTime->from_epoch(epoch => str2time('null')); # DateTime | Optional filter SMS media created after given date time
my $before = DateTime->from_epoch(epoch => str2time('null')); # DateTime | Optional filter SMS media created before given date time
my $search = "search_example"; # string | Optional search filter

eval { 
    my $result = $api_instance->get_phone_number_media(phone_number_id => $phone_number_id, page => $page, size => $size, sort => $sort, since => $since, before => $before, search => $search);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->get_phone_number_media: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **phone_number_id** | [**string**]()|  | 
 **page** | **int**| Optional page index in SMS media list pagination | [optional] [default to 0]
 **size** | **int**| Optional page size in SMS media list pagination. Maximum size is 100. Use page index and sort to page through larger results | [optional] [default to 20]
 **sort** | **string**| Optional createdAt sort direction ASC or DESC | [optional] [default to &#39;ASC&#39;]
 **since** | **DateTime**| Optional filter SMS media created after given date time | [optional] 
 **before** | **DateTime**| Optional filter SMS media created before given date time | [optional] 
 **search** | **string**| Optional search filter | [optional] 

### Return type

[**PageSmsMessageMedia**](PageSmsMessageMedia)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_phone_number_media1**
> PageSmsMessageMedia get_phone_number_media1(page => $page, size => $size, sort => $sort, since => $since, before => $before, search => $search)



### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $page = 0; # int | Optional page index in SMS media list pagination
my $size = 20; # int | Optional page size in SMS media list pagination. Maximum size is 100. Use page index and sort to page through larger results
my $sort = 'ASC'; # string | Optional createdAt sort direction ASC or DESC
my $since = DateTime->from_epoch(epoch => str2time('null')); # DateTime | Optional filter SMS media created after given date time
my $before = DateTime->from_epoch(epoch => str2time('null')); # DateTime | Optional filter SMS media created before given date time
my $search = "search_example"; # string | Optional search filter

eval { 
    my $result = $api_instance->get_phone_number_media1(page => $page, size => $size, sort => $sort, since => $since, before => $before, search => $search);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->get_phone_number_media1: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**| Optional page index in SMS media list pagination | [optional] [default to 0]
 **size** | **int**| Optional page size in SMS media list pagination. Maximum size is 100. Use page index and sort to page through larger results | [optional] [default to 20]
 **sort** | **string**| Optional createdAt sort direction ASC or DESC | [optional] [default to &#39;ASC&#39;]
 **since** | **DateTime**| Optional filter SMS media created after given date time | [optional] 
 **before** | **DateTime**| Optional filter SMS media created before given date time | [optional] 
 **search** | **string**| Optional search filter | [optional] 

### Return type

[**PageSmsMessageMedia**](PageSmsMessageMedia)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_phone_number_media_by_id**
> SmsMessageMediaDto get_phone_number_media_by_id(media_id => $media_id)



### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $media_id = null; # string | 

eval { 
    my $result = $api_instance->get_phone_number_media_by_id(media_id => $media_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->get_phone_number_media_by_id: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **media_id** | [**string**]()|  | 

### Return type

[**SmsMessageMediaDto**](SmsMessageMediaDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_phone_number_release**
> PhoneNumberReleaseProjection get_phone_number_release(release_id => $release_id)

Get phone number release

Get a released or deleted phone numbers

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $release_id = null; # string | 

eval { 
    my $result = $api_instance->get_phone_number_release(release_id => $release_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->get_phone_number_release: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **release_id** | [**string**]()|  | 

### Return type

[**PhoneNumberReleaseProjection**](PhoneNumberReleaseProjection)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_phone_number_tags**
> ARRAY[string] get_phone_number_tags(phone_number_id => $phone_number_id)

Get phone number tags

Get tags for a specific phone number

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $phone_number_id = null; # string | 

eval { 
    my $result = $api_instance->get_phone_number_tags(phone_number_id => $phone_number_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->get_phone_number_tags: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **phone_number_id** | [**string**]()|  | 

### Return type

**ARRAY[string]**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_phone_numbers**
> PagePhoneNumberProjection get_phone_numbers(phone_country => $phone_country, line_type => $line_type, carrier_name => $carrier_name, mobile_country_code => $mobile_country_code, mobile_network_code => $mobile_network_code, provider_label => $provider_label, page => $page, size => $size, sort => $sort, since => $since, before => $before, search => $search, tag => $tag, include => $include, favourite => $favourite)

Get phone numbers

List phone numbers for account

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $phone_country = "phone_country_example"; # string | Optional phone country
my $line_type = "line_type_example"; # string | Optional line type filter
my $carrier_name = "carrier_name_example"; # string | Optional carrier name filter
my $mobile_country_code = "mobile_country_code_example"; # string | Optional mobile country code filter
my $mobile_network_code = "mobile_network_code_example"; # string | Optional mobile network code filter
my $provider_label = "provider_label_example"; # string | Optional provider label filter such as T1 or T2
my $page = 0; # int | Optional page index for list pagination
my $size = 20; # int | Optional page size for list pagination
my $sort = 'ASC'; # string | Optional createdAt sort direction ASC or DESC
my $since = DateTime->from_epoch(epoch => str2time('null')); # DateTime | Filter by created at after the given timestamp
my $before = DateTime->from_epoch(epoch => str2time('null')); # DateTime | Filter by created at before the given timestamp
my $search = "search_example"; # string | Optional search filter
my $tag = [("null")]; # ARRAY[string] | Optional tags to filter by. A phone must include all provided tags
my $include = [("null")]; # ARRAY[string] | Optional phoneIds to include in result
my $favourite = false; # boolean | Optionally filter results for favourites only

eval { 
    my $result = $api_instance->get_phone_numbers(phone_country => $phone_country, line_type => $line_type, carrier_name => $carrier_name, mobile_country_code => $mobile_country_code, mobile_network_code => $mobile_network_code, provider_label => $provider_label, page => $page, size => $size, sort => $sort, since => $since, before => $before, search => $search, tag => $tag, include => $include, favourite => $favourite);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->get_phone_numbers: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **phone_country** | **string**| Optional phone country | [optional] 
 **line_type** | **string**| Optional line type filter | [optional] 
 **carrier_name** | **string**| Optional carrier name filter | [optional] 
 **mobile_country_code** | **string**| Optional mobile country code filter | [optional] 
 **mobile_network_code** | **string**| Optional mobile network code filter | [optional] 
 **provider_label** | **string**| Optional provider label filter such as T1 or T2 | [optional] 
 **page** | **int**| Optional page index for list pagination | [optional] [default to 0]
 **size** | **int**| Optional page size for list pagination | [optional] [default to 20]
 **sort** | **string**| Optional createdAt sort direction ASC or DESC | [optional] [default to &#39;ASC&#39;]
 **since** | **DateTime**| Filter by created at after the given timestamp | [optional] 
 **before** | **DateTime**| Filter by created at before the given timestamp | [optional] 
 **search** | **string**| Optional search filter | [optional] 
 **tag** | [**ARRAY[string]**](string)| Optional tags to filter by. A phone must include all provided tags | [optional] 
 **include** | [**ARRAY[string]**](string)| Optional phoneIds to include in result | [optional] 
 **favourite** | **boolean**| Optionally filter results for favourites only | [optional] [default to false]

### Return type

[**PagePhoneNumberProjection**](PagePhoneNumberProjection)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_phone_plans**
> ARRAY[PhonePlanDto] get_phone_plans()

Get phone plans

Get phone number plans

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);


eval { 
    my $result = $api_instance->get_phone_plans();
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->get_phone_plans: $@\n";
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**ARRAY[PhonePlanDto]**](PhonePlanDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_phone_plans_availability**
> PhonePlanAvailability get_phone_plans_availability()

Get phone plans availability

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);


eval { 
    my $result = $api_instance->get_phone_plans_availability();
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->get_phone_plans_availability: $@\n";
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**PhonePlanAvailability**](PhonePlanAvailability)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_phone_pool**
> PhonePoolDetailDto get_phone_pool(pool_id => $pool_id)

Get phone pool

Get phone pool details by ID

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $pool_id = null; # string | 

eval { 
    my $result = $api_instance->get_phone_pool(pool_id => $pool_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->get_phone_pool: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pool_id** | [**string**]()|  | 

### Return type

[**PhonePoolDetailDto**](PhonePoolDetailDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_phone_pool_by_name**
> PhonePoolDetailDto get_phone_pool_by_name(name => $name)

Get phone pool by name

Get phone pool details by name

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $name = "name_example"; # string | 

eval { 
    my $result = $api_instance->get_phone_pool_by_name(name => $name);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->get_phone_pool_by_name: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **name** | **string**|  | 

### Return type

[**PhonePoolDetailDto**](PhonePoolDetailDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_phone_pools**
> ARRAY[PhonePoolDto] get_phone_pools()

Get phone pools

List phone pools for the authenticated user

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);


eval { 
    my $result = $api_instance->get_phone_pools();
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->get_phone_pools: $@\n";
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**ARRAY[PhonePoolDto]**](PhonePoolDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_phone_provisioning_capabilities**
> PhoneProviderCapabilitiesResult get_phone_provisioning_capabilities(phone_country => $phone_country, provider_label => $provider_label)

Get phone provisioning capabilities

Get supported provider-country variant capabilities for advanced provisioning

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $phone_country = "phone_country_example"; # string | 
my $provider_label = "provider_label_example"; # string | 

eval { 
    my $result = $api_instance->get_phone_provisioning_capabilities(phone_country => $phone_country, provider_label => $provider_label);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->get_phone_provisioning_capabilities: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **phone_country** | **string**|  | 
 **provider_label** | **string**|  | [optional] 

### Return type

[**PhoneProviderCapabilitiesResult**](PhoneProviderCapabilitiesResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_phone_provisioning_job**
> PhoneProvisioningJobDto get_phone_provisioning_job(job_id => $job_id)

Get phone provisioning job

Get advanced phone provisioning job status

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $job_id = null; # string | 

eval { 
    my $result = $api_instance->get_phone_provisioning_job(job_id => $job_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->get_phone_provisioning_job: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **job_id** | [**string**]()|  | 

### Return type

[**PhoneProvisioningJobDto**](PhoneProvisioningJobDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_phone_sms_prepaid_credit**
> PhoneSmsPrepaidCreditDto get_phone_sms_prepaid_credit(credit_id => $credit_id)

Get SMS prepaid credit

Get a specific SMS prepaid credit balance for the authenticated account

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $credit_id = null; # string | 

eval { 
    my $result = $api_instance->get_phone_sms_prepaid_credit(credit_id => $credit_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->get_phone_sms_prepaid_credit: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **credit_id** | [**string**]()|  | 

### Return type

[**PhoneSmsPrepaidCreditDto**](PhoneSmsPrepaidCreditDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_phone_sms_prepaid_credits**
> PhoneSmsPrepaidCreditsDto get_phone_sms_prepaid_credits()

Get SMS prepaid credits

List SMS prepaid credits for the authenticated account

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);


eval { 
    my $result = $api_instance->get_phone_sms_prepaid_credits();
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->get_phone_sms_prepaid_credits: $@\n";
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**PhoneSmsPrepaidCreditsDto**](PhoneSmsPrepaidCreditsDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_phone_summary**
> PhoneSummaryDto get_phone_summary()

Get phone summary

Get overview of assigned phones

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);


eval { 
    my $result = $api_instance->get_phone_summary();
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->get_phone_summary: $@\n";
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**PhoneSummaryDto**](PhoneSummaryDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_phone_tags**
> ARRAY[string] get_phone_tags(search => $search)

Get phone tags

List all unique tags used by your phone numbers

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $search = "search_example"; # string | Optional search filter

eval { 
    my $result = $api_instance->get_phone_tags(search => $search);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->get_phone_tags: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **search** | **string**| Optional search filter | [optional] 

### Return type

**ARRAY[string]**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_sent_sms_by_phone_number**
> PageSentSmsProjection get_sent_sms_by_phone_number(phone_number_id => $phone_number_id, page => $page, size => $size, sort => $sort, since => $since, before => $before, search => $search)

List sent TXT messages for a phone number

Get sent SMS messages for a phone number

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $phone_number_id = null; # string | 
my $page = 0; # int | Optional page index in SMS list pagination
my $size = 20; # int | Optional page size in SMS list pagination. Maximum size is 100. Use page index and sort to page through larger results
my $sort = 'ASC'; # string | Optional createdAt sort direction ASC or DESC
my $since = DateTime->from_epoch(epoch => str2time('null')); # DateTime | Optional filter SMSs received after given date time
my $before = DateTime->from_epoch(epoch => str2time('null')); # DateTime | Optional filter SMSs received before given date time
my $search = "search_example"; # string | Optional search filter

eval { 
    my $result = $api_instance->get_sent_sms_by_phone_number(phone_number_id => $phone_number_id, page => $page, size => $size, sort => $sort, since => $since, before => $before, search => $search);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->get_sent_sms_by_phone_number: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **phone_number_id** | [**string**]()|  | 
 **page** | **int**| Optional page index in SMS list pagination | [optional] [default to 0]
 **size** | **int**| Optional page size in SMS list pagination. Maximum size is 100. Use page index and sort to page through larger results | [optional] [default to 20]
 **sort** | **string**| Optional createdAt sort direction ASC or DESC | [optional] [default to &#39;ASC&#39;]
 **since** | **DateTime**| Optional filter SMSs received after given date time | [optional] 
 **before** | **DateTime**| Optional filter SMSs received before given date time | [optional] 
 **search** | **string**| Optional search filter | [optional] 

### Return type

[**PageSentSmsProjection**](PageSentSmsProjection)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_sms_by_phone_number**
> PageSmsProjection get_sms_by_phone_number(phone_number_id => $phone_number_id, page => $page, size => $size, sort => $sort, unread_only => $unread_only, since => $since, before => $before, search => $search, favourite => $favourite)

List SMS messages for a phone number

Get SMS messages for a phone number

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $phone_number_id = null; # string | 
my $page = 0; # int | Optional page index in SMS list pagination
my $size = 20; # int | Optional page size in SMS list pagination. Maximum size is 100. Use page index and sort to page through larger results
my $sort = 'ASC'; # string | Optional createdAt sort direction ASC or DESC
my $unread_only = false; # boolean | Optional filter for unread SMS only. All SMS are considered unread until they are viewed in the dashboard or requested directly
my $since = DateTime->from_epoch(epoch => str2time('null')); # DateTime | Optional filter SMSs received after given date time
my $before = DateTime->from_epoch(epoch => str2time('null')); # DateTime | Optional filter SMSs received before given date time
my $search = "search_example"; # string | Optional search filter
my $favourite = false; # boolean | Optionally filter results for favourites only

eval { 
    my $result = $api_instance->get_sms_by_phone_number(phone_number_id => $phone_number_id, page => $page, size => $size, sort => $sort, unread_only => $unread_only, since => $since, before => $before, search => $search, favourite => $favourite);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->get_sms_by_phone_number: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **phone_number_id** | [**string**]()|  | 
 **page** | **int**| Optional page index in SMS list pagination | [optional] [default to 0]
 **size** | **int**| Optional page size in SMS list pagination. Maximum size is 100. Use page index and sort to page through larger results | [optional] [default to 20]
 **sort** | **string**| Optional createdAt sort direction ASC or DESC | [optional] [default to &#39;ASC&#39;]
 **unread_only** | **boolean**| Optional filter for unread SMS only. All SMS are considered unread until they are viewed in the dashboard or requested directly | [optional] [default to false]
 **since** | **DateTime**| Optional filter SMSs received after given date time | [optional] 
 **before** | **DateTime**| Optional filter SMSs received before given date time | [optional] 
 **search** | **string**| Optional search filter | [optional] 
 **favourite** | **boolean**| Optionally filter results for favourites only | [optional] [default to false]

### Return type

[**PageSmsProjection**](PageSmsProjection)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **reassign_phone_number_release**
> PhoneNumberDto reassign_phone_number_release(release_id => $release_id)

Reassign phone number release

Reassign phone number that was released or deleted

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $release_id = null; # string | 

eval { 
    my $result = $api_instance->reassign_phone_number_release(release_id => $release_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->reassign_phone_number_release: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **release_id** | [**string**]()|  | 

### Return type

[**PhoneNumberDto**](PhoneNumberDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **release_phone_pool_lease**
> release_phone_pool_lease(pool_id => $pool_id, lease_id => $lease_id)

Release phone pool lease

Release an active phone pool lease

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $pool_id = null; # string | 
my $lease_id = null; # string | 

eval { 
    $api_instance->release_phone_pool_lease(pool_id => $pool_id, lease_id => $lease_id);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->release_phone_pool_lease: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pool_id** | [**string**]()|  | 
 **lease_id** | [**string**]()|  | 

### Return type

void (empty response body)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **remove_phone_number_from_phone_pool**
> remove_phone_number_from_phone_pool(pool_id => $pool_id, phone_number_id => $phone_number_id)

Remove phone number from phone pool

Remove a phone number from a pool. If the number is leased from this pool the lease is released.

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $pool_id = null; # string | 
my $phone_number_id = null; # string | 

eval { 
    $api_instance->remove_phone_number_from_phone_pool(pool_id => $pool_id, phone_number_id => $phone_number_id);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->remove_phone_number_from_phone_pool: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pool_id** | [**string**]()|  | 
 **phone_number_id** | [**string**]()|  | 

### Return type

void (empty response body)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **remove_phone_number_tags**
> PhoneNumberDto remove_phone_number_tags(phone_number_id => $phone_number_id, phone_number_tags_options => $phone_number_tags_options)

Remove phone number tags

Remove one or more tags from a phone number

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $phone_number_id = null; # string | 
my $phone_number_tags_options = MailSlurp::Object::PhoneNumberTagsOptions->new(); # PhoneNumberTagsOptions | 

eval { 
    my $result = $api_instance->remove_phone_number_tags(phone_number_id => $phone_number_id, phone_number_tags_options => $phone_number_tags_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->remove_phone_number_tags: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **phone_number_id** | [**string**]()|  | 
 **phone_number_tags_options** | [**PhoneNumberTagsOptions**](PhoneNumberTagsOptions)|  | 

### Return type

[**PhoneNumberDto**](PhoneNumberDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **search_available_phone_numbers**
> AvailablePhoneNumbersResult search_available_phone_numbers(search_available_phone_numbers_options => $search_available_phone_numbers_options)

Search available phone numbers

Search available numbers for advanced provisioning

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $search_available_phone_numbers_options = MailSlurp::Object::SearchAvailablePhoneNumbersOptions->new(); # SearchAvailablePhoneNumbersOptions | 

eval { 
    my $result = $api_instance->search_available_phone_numbers(search_available_phone_numbers_options => $search_available_phone_numbers_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->search_available_phone_numbers: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **search_available_phone_numbers_options** | [**SearchAvailablePhoneNumbersOptions**](SearchAvailablePhoneNumbersOptions)|  | 

### Return type

[**AvailablePhoneNumbersResult**](AvailablePhoneNumbersResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **send_sms_from_phone_number**
> SentSmsDto send_sms_from_phone_number(phone_number_id => $phone_number_id, sms_send_options => $sms_send_options)

Send TXT message from a phone number

Send SMS from a phone number

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $phone_number_id = null; # string | 
my $sms_send_options = MailSlurp::Object::SmsSendOptions->new(); # SmsSendOptions | 

eval { 
    my $result = $api_instance->send_sms_from_phone_number(phone_number_id => $phone_number_id, sms_send_options => $sms_send_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->send_sms_from_phone_number: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **phone_number_id** | [**string**]()|  | 
 **sms_send_options** | [**SmsSendOptions**](SmsSendOptions)|  | 

### Return type

[**SentSmsDto**](SentSmsDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **set_consent_status**
> ConsentStatusDto set_consent_status(agree => $agree)

Set consent status

Give or revoke consent for phone usage

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $agree = null; # boolean | 

eval { 
    my $result = $api_instance->set_consent_status(agree => $agree);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->set_consent_status: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **agree** | **boolean**|  | 

### Return type

[**ConsentStatusDto**](ConsentStatusDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **set_phone_favourited**
> PhoneNumberDto set_phone_favourited(phone_number_id => $phone_number_id, set_phone_favourited_options => $set_phone_favourited_options)

Set phone favourited state

Set and return new favorite state for a phone

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $phone_number_id = null; # string | ID of phone to set favourite state
my $set_phone_favourited_options = MailSlurp::Object::SetPhoneFavouritedOptions->new(); # SetPhoneFavouritedOptions | 

eval { 
    my $result = $api_instance->set_phone_favourited(phone_number_id => $phone_number_id, set_phone_favourited_options => $set_phone_favourited_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->set_phone_favourited: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **phone_number_id** | [**string**]()| ID of phone to set favourite state | 
 **set_phone_favourited_options** | [**SetPhoneFavouritedOptions**](SetPhoneFavouritedOptions)|  | 

### Return type

[**PhoneNumberDto**](PhoneNumberDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **set_phone_number_tags**
> PhoneNumberDto set_phone_number_tags(phone_number_id => $phone_number_id, phone_number_tags_options => $phone_number_tags_options)

Set phone number tags

Replace all tags on a phone number

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $phone_number_id = null; # string | 
my $phone_number_tags_options = MailSlurp::Object::PhoneNumberTagsOptions->new(); # PhoneNumberTagsOptions | 

eval { 
    my $result = $api_instance->set_phone_number_tags(phone_number_id => $phone_number_id, phone_number_tags_options => $phone_number_tags_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->set_phone_number_tags: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **phone_number_id** | [**string**]()|  | 
 **phone_number_tags_options** | [**PhoneNumberTagsOptions**](PhoneNumberTagsOptions)|  | 

### Return type

[**PhoneNumberDto**](PhoneNumberDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **test_phone_number_send_sms**
> test_phone_number_send_sms(phone_number_id => $phone_number_id, test_phone_number_options => $test_phone_number_options, x_test_id => $x_test_id)

Test sending an SMS to a number

Test a phone number by sending an SMS to it. NOTE this is only for internal use to check that a phone number is working. For end-to-end phone testing see https://docs.mailslurp.com/txt-sms/

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $phone_number_id = null; # string | 
my $test_phone_number_options = MailSlurp::Object::TestPhoneNumberOptions->new(); # TestPhoneNumberOptions | 
my $x_test_id = "x_test_id_example"; # string | 

eval { 
    $api_instance->test_phone_number_send_sms(phone_number_id => $phone_number_id, test_phone_number_options => $test_phone_number_options, x_test_id => $x_test_id);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->test_phone_number_send_sms: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **phone_number_id** | [**string**]()|  | 
 **test_phone_number_options** | [**TestPhoneNumberOptions**](TestPhoneNumberOptions)|  | 
 **x_test_id** | **string**|  | [optional] 

### Return type

void (empty response body)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **update_phone_number**
> PhoneNumberDto update_phone_number(phone_number_id => $phone_number_id, update_phone_number_options => $update_phone_number_options)

Update a phone number

Set field for phone number

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $phone_number_id = null; # string | ID of phone to set favourite state
my $update_phone_number_options = MailSlurp::Object::UpdatePhoneNumberOptions->new(); # UpdatePhoneNumberOptions | 

eval { 
    my $result = $api_instance->update_phone_number(phone_number_id => $phone_number_id, update_phone_number_options => $update_phone_number_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->update_phone_number: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **phone_number_id** | [**string**]()| ID of phone to set favourite state | 
 **update_phone_number_options** | [**UpdatePhoneNumberOptions**](UpdatePhoneNumberOptions)|  | 

### Return type

[**PhoneNumberDto**](PhoneNumberDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **update_phone_pool**
> PhonePoolDetailDto update_phone_pool(pool_id => $pool_id, update_phone_pool_options => $update_phone_pool_options)

Update phone pool

Update phone pool metadata such as name or description

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $pool_id = null; # string | 
my $update_phone_pool_options = MailSlurp::Object::UpdatePhonePoolOptions->new(); # UpdatePhonePoolOptions | 

eval { 
    my $result = $api_instance->update_phone_pool(pool_id => $pool_id, update_phone_pool_options => $update_phone_pool_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->update_phone_pool: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pool_id** | [**string**]()|  | 
 **update_phone_pool_options** | [**UpdatePhonePoolOptions**](UpdatePhonePoolOptions)|  | 

### Return type

[**PhonePoolDetailDto**](PhonePoolDetailDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **validate_phone_number**
> PhoneNumberValidationDto validate_phone_number(validate_phone_number_options => $validate_phone_number_options)

Verify validity of a phone number

Validate a phone number

### Example 
```perl
use Data::Dumper;
use MailSlurp::PhoneControllerApi;
my $api_instance = MailSlurp::PhoneControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $validate_phone_number_options = MailSlurp::Object::ValidatePhoneNumberOptions->new(); # ValidatePhoneNumberOptions | 

eval { 
    my $result = $api_instance->validate_phone_number(validate_phone_number_options => $validate_phone_number_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling PhoneControllerApi->validate_phone_number: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **validate_phone_number_options** | [**ValidatePhoneNumberOptions**](ValidatePhoneNumberOptions)|  | 

### Return type

[**PhoneNumberValidationDto**](PhoneNumberValidationDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)


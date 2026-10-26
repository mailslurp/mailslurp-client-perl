# MailSlurp::ApiSendingConnectionControllerApi

## Load the API package
```perl
use MailSlurp::Object::ApiSendingConnectionControllerApi;
```

All URIs are relative to *https://api.mailslurp.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_sending_connection**](ApiSendingConnectionControllerApi#create_sending_connection) | **POST** /sending-connections | Create a sending connection
[**delete_delivery_sender_seats**](ApiSendingConnectionControllerApi#delete_delivery_sender_seats) | **DELETE** /sending-connections/sender-seats | Cancel purchased Delivery Sender seats
[**delete_sending_connection**](ApiSendingConnectionControllerApi#delete_sending_connection) | **DELETE** /sending-connections/{connectionId} | Disconnect a sending connection
[**disable_sending_connection**](ApiSendingConnectionControllerApi#disable_sending_connection) | **DELETE** /sending-connections/{connectionId}/enable | Disable Delivery Sender capacity
[**enable_sending_connection**](ApiSendingConnectionControllerApi#enable_sending_connection) | **POST** /sending-connections/{connectionId}/enable | Enable a verified Delivery Sender
[**get_delivery_sender_capacity**](ApiSendingConnectionControllerApi#get_delivery_sender_capacity) | **GET** /sending-connections/capacity | Get shared Delivery Sender capacity
[**get_sending_connection**](ApiSendingConnectionControllerApi#get_sending_connection) | **GET** /sending-connections/{connectionId} | Get a sending connection
[**get_sending_connection_providers**](ApiSendingConnectionControllerApi#get_sending_connection_providers) | **GET** /sending-connections/providers | List sending connection providers
[**get_sending_connections**](ApiSendingConnectionControllerApi#get_sending_connections) | **GET** /sending-connections | List sending connections
[**probe_sending_connection_delivery**](ApiSendingConnectionControllerApi#probe_sending_connection_delivery) | **POST** /sending-connections/{connectionId}/delivery-probe | Send an unbilled delivery test to a temporary MailSlurp inbox
[**rotate_sending_connection_credentials**](ApiSendingConnectionControllerApi#rotate_sending_connection_credentials) | **POST** /sending-connections/{connectionId}/credentials | Rotate sending connection credentials
[**update_delivery_sender_seats**](ApiSendingConnectionControllerApi#update_delivery_sender_seats) | **PUT** /sending-connections/sender-seats | Update purchased Delivery Sender seats
[**update_sending_connection**](ApiSendingConnectionControllerApi#update_sending_connection) | **PATCH** /sending-connections/{connectionId} | Update a sending connection
[**verify_sending_connection**](ApiSendingConnectionControllerApi#verify_sending_connection) | **POST** /sending-connections/{connectionId}/verify | Verify a sending connection


# **create_sending_connection**
> SendingConnectionDto create_sending_connection(create_sending_connection_options => $create_sending_connection_options)

Create a sending connection

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiSendingConnectionControllerApi;
my $api_instance = MailSlurp::ApiSendingConnectionControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $create_sending_connection_options = MailSlurp::Object::CreateSendingConnectionOptions->new(); # CreateSendingConnectionOptions | 

eval { 
    my $result = $api_instance->create_sending_connection(create_sending_connection_options => $create_sending_connection_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiSendingConnectionControllerApi->create_sending_connection: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_sending_connection_options** | [**CreateSendingConnectionOptions**](CreateSendingConnectionOptions)|  | 

### Return type

[**SendingConnectionDto**](SendingConnectionDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **delete_delivery_sender_seats**
> DeliverySenderCapacityDto delete_delivery_sender_seats()

Cancel purchased Delivery Sender seats

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiSendingConnectionControllerApi;
my $api_instance = MailSlurp::ApiSendingConnectionControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);


eval { 
    my $result = $api_instance->delete_delivery_sender_seats();
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiSendingConnectionControllerApi->delete_delivery_sender_seats: $@\n";
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**DeliverySenderCapacityDto**](DeliverySenderCapacityDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **delete_sending_connection**
> delete_sending_connection(connection_id => $connection_id)

Disconnect a sending connection

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiSendingConnectionControllerApi;
my $api_instance = MailSlurp::ApiSendingConnectionControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $connection_id = null; # string | 

eval { 
    $api_instance->delete_sending_connection(connection_id => $connection_id);
};
if ($@) {
    warn "Exception when calling ApiSendingConnectionControllerApi->delete_sending_connection: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **connection_id** | [**string**]()|  | 

### Return type

void (empty response body)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **disable_sending_connection**
> SendingConnectionDto disable_sending_connection(connection_id => $connection_id)

Disable Delivery Sender capacity

Releases this connection's shared sender allocation while retaining its verified credentials.

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiSendingConnectionControllerApi;
my $api_instance = MailSlurp::ApiSendingConnectionControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $connection_id = null; # string | 

eval { 
    my $result = $api_instance->disable_sending_connection(connection_id => $connection_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiSendingConnectionControllerApi->disable_sending_connection: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **connection_id** | [**string**]()|  | 

### Return type

[**SendingConnectionDto**](SendingConnectionDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **enable_sending_connection**
> SendingConnectionDto enable_sending_connection(connection_id => $connection_id)

Enable a verified Delivery Sender

Allocates shared sender capacity. Included capacity is used first and supported additional capacity is added to the existing subscription when possible.

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiSendingConnectionControllerApi;
my $api_instance = MailSlurp::ApiSendingConnectionControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $connection_id = null; # string | 

eval { 
    my $result = $api_instance->enable_sending_connection(connection_id => $connection_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiSendingConnectionControllerApi->enable_sending_connection: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **connection_id** | [**string**]()|  | 

### Return type

[**SendingConnectionDto**](SendingConnectionDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_delivery_sender_capacity**
> DeliverySenderCapacityDto get_delivery_sender_capacity()

Get shared Delivery Sender capacity

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiSendingConnectionControllerApi;
my $api_instance = MailSlurp::ApiSendingConnectionControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);


eval { 
    my $result = $api_instance->get_delivery_sender_capacity();
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiSendingConnectionControllerApi->get_delivery_sender_capacity: $@\n";
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**DeliverySenderCapacityDto**](DeliverySenderCapacityDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_sending_connection**
> SendingConnectionDto get_sending_connection(connection_id => $connection_id)

Get a sending connection

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiSendingConnectionControllerApi;
my $api_instance = MailSlurp::ApiSendingConnectionControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $connection_id = null; # string | 

eval { 
    my $result = $api_instance->get_sending_connection(connection_id => $connection_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiSendingConnectionControllerApi->get_sending_connection: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **connection_id** | [**string**]()|  | 

### Return type

[**SendingConnectionDto**](SendingConnectionDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_sending_connection_providers**
> ARRAY[SendingConnectionProviderDto] get_sending_connection_providers()

List sending connection providers

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiSendingConnectionControllerApi;
my $api_instance = MailSlurp::ApiSendingConnectionControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);


eval { 
    my $result = $api_instance->get_sending_connection_providers();
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiSendingConnectionControllerApi->get_sending_connection_providers: $@\n";
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**ARRAY[SendingConnectionProviderDto]**](SendingConnectionProviderDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_sending_connections**
> ARRAY[SendingConnectionDto] get_sending_connections()

List sending connections

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiSendingConnectionControllerApi;
my $api_instance = MailSlurp::ApiSendingConnectionControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);


eval { 
    my $result = $api_instance->get_sending_connections();
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiSendingConnectionControllerApi->get_sending_connections: $@\n";
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**ARRAY[SendingConnectionDto]**](SendingConnectionDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **probe_sending_connection_delivery**
> SendingConnectionDeliveryProbeDto probe_sending_connection_delivery(connection_id => $connection_id)

Send an unbilled delivery test to a temporary MailSlurp inbox

Uses only the selected customer-owned connection. A successful receipt proves provider acceptance and delivery to MailSlurp, not Gmail or Outlook placement.

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiSendingConnectionControllerApi;
my $api_instance = MailSlurp::ApiSendingConnectionControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $connection_id = null; # string | 

eval { 
    my $result = $api_instance->probe_sending_connection_delivery(connection_id => $connection_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiSendingConnectionControllerApi->probe_sending_connection_delivery: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **connection_id** | [**string**]()|  | 

### Return type

[**SendingConnectionDeliveryProbeDto**](SendingConnectionDeliveryProbeDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **rotate_sending_connection_credentials**
> SendingConnectionDto rotate_sending_connection_credentials(connection_id => $connection_id, rotate_sending_connection_credentials_options => $rotate_sending_connection_credentials_options)

Rotate sending connection credentials

Verifies supported replacement credentials before atomically replacing the encrypted credential envelope.

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiSendingConnectionControllerApi;
my $api_instance = MailSlurp::ApiSendingConnectionControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $connection_id = null; # string | 
my $rotate_sending_connection_credentials_options = MailSlurp::Object::RotateSendingConnectionCredentialsOptions->new(); # RotateSendingConnectionCredentialsOptions | 

eval { 
    my $result = $api_instance->rotate_sending_connection_credentials(connection_id => $connection_id, rotate_sending_connection_credentials_options => $rotate_sending_connection_credentials_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiSendingConnectionControllerApi->rotate_sending_connection_credentials: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **connection_id** | [**string**]()|  | 
 **rotate_sending_connection_credentials_options** | [**RotateSendingConnectionCredentialsOptions**](RotateSendingConnectionCredentialsOptions)|  | 

### Return type

[**SendingConnectionDto**](SendingConnectionDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **update_delivery_sender_seats**
> DeliverySenderCapacityDto update_delivery_sender_seats(update_delivery_sender_seats_options => $update_delivery_sender_seats_options)

Update purchased Delivery Sender seats

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiSendingConnectionControllerApi;
my $api_instance = MailSlurp::ApiSendingConnectionControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $update_delivery_sender_seats_options = MailSlurp::Object::UpdateDeliverySenderSeatsOptions->new(); # UpdateDeliverySenderSeatsOptions | 

eval { 
    my $result = $api_instance->update_delivery_sender_seats(update_delivery_sender_seats_options => $update_delivery_sender_seats_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiSendingConnectionControllerApi->update_delivery_sender_seats: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **update_delivery_sender_seats_options** | [**UpdateDeliverySenderSeatsOptions**](UpdateDeliverySenderSeatsOptions)|  | 

### Return type

[**DeliverySenderCapacityDto**](DeliverySenderCapacityDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **update_sending_connection**
> SendingConnectionDto update_sending_connection(connection_id => $connection_id, update_sending_connection_options => $update_sending_connection_options)

Update a sending connection

Updates non-secret connection metadata. Use the credentials endpoint to replace supported SMTP or API-key credentials.

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiSendingConnectionControllerApi;
my $api_instance = MailSlurp::ApiSendingConnectionControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $connection_id = null; # string | 
my $update_sending_connection_options = MailSlurp::Object::UpdateSendingConnectionOptions->new(); # UpdateSendingConnectionOptions | 

eval { 
    my $result = $api_instance->update_sending_connection(connection_id => $connection_id, update_sending_connection_options => $update_sending_connection_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiSendingConnectionControllerApi->update_sending_connection: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **connection_id** | [**string**]()|  | 
 **update_sending_connection_options** | [**UpdateSendingConnectionOptions**](UpdateSendingConnectionOptions)|  | 

### Return type

[**SendingConnectionDto**](SendingConnectionDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **verify_sending_connection**
> SendingConnectionDto verify_sending_connection(connection_id => $connection_id)

Verify a sending connection

Verifies the customer credential without enabling billable sender capacity. A consuming product enables the shared Delivery Sender seat when sending starts.

### Example 
```perl
use Data::Dumper;
use MailSlurp::ApiSendingConnectionControllerApi;
my $api_instance = MailSlurp::ApiSendingConnectionControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $connection_id = null; # string | 

eval { 
    my $result = $api_instance->verify_sending_connection(connection_id => $connection_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling ApiSendingConnectionControllerApi->verify_sending_connection: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **connection_id** | [**string**]()|  | 

### Return type

[**SendingConnectionDto**](SendingConnectionDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)


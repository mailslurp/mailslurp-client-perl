# MailSlurp::DevicePreviewsControllerApi

## Load the API package
```perl
use MailSlurp::Object::DevicePreviewsControllerApi;
```

All URIs are relative to *https://api.mailslurp.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**cancel_device_preview_run**](DevicePreviewsControllerApi#cancel_device_preview_run) | **POST** /emails/device-previews/{runId}/cancel | Cancel a running device preview run
[**create_device_preview_feedback**](DevicePreviewsControllerApi#create_device_preview_feedback) | **POST** /emails/device-previews/feedback | Create device preview feedback
[**create_device_preview_folder**](DevicePreviewsControllerApi#create_device_preview_folder) | **POST** /emails/device-previews/folders | Create a device preview folder
[**create_device_preview_import_address**](DevicePreviewsControllerApi#create_device_preview_import_address) | **POST** /emails/device-previews/import-addresses | Create a temporary email address for device preview import
[**create_device_preview_inbox_list_run**](DevicePreviewsControllerApi#create_device_preview_inbox_list_run) | **POST** /emails/device-previews/{runId}/inbox-list | Capture the inbox list for a device preview run
[**create_device_preview_profile**](DevicePreviewsControllerApi#create_device_preview_profile) | **POST** /emails/device-previews/profiles | Create a device preview profile
[**create_device_preview_run**](DevicePreviewsControllerApi#create_device_preview_run) | **POST** /emails/{emailId}/device-previews | Create a new device preview run for an email
[**create_device_preview_run_from_file**](DevicePreviewsControllerApi#create_device_preview_run_from_file) | **POST** /emails/device-previews/import/file | Create a device preview run from an HTML, EML, or ZIP file
[**create_device_preview_run_from_html_import**](DevicePreviewsControllerApi#create_device_preview_run_from_html_import) | **POST** /emails/device-previews/import/html | Create a device preview run from HTML
[**create_device_preview_run_from_import**](DevicePreviewsControllerApi#create_device_preview_run_from_import) | **POST** /emails/device-previews/import | Create a device preview run from imported raw MIME
[**create_device_preview_run_from_multipart_import**](DevicePreviewsControllerApi#create_device_preview_run_from_multipart_import) | **POST** /emails/device-previews/import/multipart | Create a device preview run from multipart EML upload
[**create_device_preview_run_from_raw_import**](DevicePreviewsControllerApi#create_device_preview_run_from_raw_import) | **POST** /emails/device-previews/import/raw | Create a device preview run from raw MIME bytes
[**create_device_preview_run_review_decision**](DevicePreviewsControllerApi#create_device_preview_run_review_decision) | **POST** /emails/device-previews/{runId}/review | Approve a device preview run or request changes
[**create_device_preview_share_link**](DevicePreviewsControllerApi#create_device_preview_share_link) | **POST** /emails/device-previews/{runId}/share-links | Create a share link for a device preview run
[**delete_device_preview_folder**](DevicePreviewsControllerApi#delete_device_preview_folder) | **DELETE** /emails/device-previews/folders/{folderId} | Delete a folder, preserving renders and child folders
[**delete_device_preview_profile**](DevicePreviewsControllerApi#delete_device_preview_profile) | **DELETE** /emails/device-previews/profiles/{profileId} | Delete a device preview profile
[**delete_device_preview_run**](DevicePreviewsControllerApi#delete_device_preview_run) | **DELETE** /emails/device-previews/{runId} | Delete local device preview run data
[**delete_device_preview_share_link**](DevicePreviewsControllerApi#delete_device_preview_share_link) | **DELETE** /emails/device-previews/share-links/{shareLinkId} | Revoke a device preview share link
[**download_device_preview_email_submission_source_email**](DevicePreviewsControllerApi#download_device_preview_email_submission_source_email) | **GET** /emails/device-previews/email-submissions/{submissionId}/source-email/raw | Download the original RFC822 email for a device preview submission
[**download_device_preview_run_source_email**](DevicePreviewsControllerApi#download_device_preview_run_source_email) | **GET** /emails/device-previews/{runId}/source-email/raw | Download the original RFC822 email for a device preview run
[**ensure_device_preview_run**](DevicePreviewsControllerApi#ensure_device_preview_run) | **PUT** /emails/{emailId}/device-previews/latest | Return active run for email or create one when none exists
[**get_device_preview_email_domain_or_create**](DevicePreviewsControllerApi#get_device_preview_email_domain_or_create) | **PUT** /emails/device-previews/email-domain | Return account device preview email domain setup or create one
[**get_device_preview_email_runs**](DevicePreviewsControllerApi#get_device_preview_email_runs) | **GET** /emails/device-previews/email-runs | List device preview runs created from account email domains
[**get_device_preview_email_submission_source_email**](DevicePreviewsControllerApi#get_device_preview_email_submission_source_email) | **GET** /emails/device-previews/email-submissions/{submissionId}/source-email | Get the original email content for a device preview submission
[**get_device_preview_email_submissions**](DevicePreviewsControllerApi#get_device_preview_email_submissions) | **GET** /emails/device-previews/email-submissions | List received device preview email submissions
[**get_device_preview_feedback**](DevicePreviewsControllerApi#get_device_preview_feedback) | **GET** /emails/device-previews/feedback/{feedbackId} | Get a single device preview feedback item
[**get_device_preview_feedback_items**](DevicePreviewsControllerApi#get_device_preview_feedback_items) | **GET** /emails/device-previews/feedback | List device preview feedback
[**get_device_preview_folder**](DevicePreviewsControllerApi#get_device_preview_folder) | **GET** /emails/device-previews/folders/{folderId} | Get a device preview folder
[**get_device_preview_folders**](DevicePreviewsControllerApi#get_device_preview_folders) | **GET** /emails/device-previews/folders | List device preview folders
[**get_device_preview_import_address**](DevicePreviewsControllerApi#get_device_preview_import_address) | **GET** /emails/device-previews/import-addresses/{sessionId} | Get temporary device preview import address status
[**get_device_preview_native_target_availability**](DevicePreviewsControllerApi#get_device_preview_native_target_availability) | **GET** /emails/device-previews/native-targets/availability | Get native device preview target availability
[**get_device_preview_profile**](DevicePreviewsControllerApi#get_device_preview_profile) | **GET** /emails/device-previews/profiles/{profileId} | Get a device preview profile
[**get_device_preview_profiles**](DevicePreviewsControllerApi#get_device_preview_profiles) | **GET** /emails/device-previews/profiles | List device preview profiles
[**get_device_preview_run**](DevicePreviewsControllerApi#get_device_preview_run) | **GET** /emails/device-previews/{runId} | Get device preview run status
[**get_device_preview_run_provider_progress**](DevicePreviewsControllerApi#get_device_preview_run_provider_progress) | **GET** /emails/device-previews/{runId}/providers/{provider} | Get provider-level progress for a device preview run
[**get_device_preview_run_results**](DevicePreviewsControllerApi#get_device_preview_run_results) | **GET** /emails/device-previews/{runId}/results | Get device preview run results
[**get_device_preview_run_review**](DevicePreviewsControllerApi#get_device_preview_run_review) | **GET** /emails/device-previews/{runId}/review | Get the review status and decision history of a device preview run
[**get_device_preview_run_screenshot**](DevicePreviewsControllerApi#get_device_preview_run_screenshot) | **GET** /emails/device-previews/{runId}/screenshots/{screenshotId}/image | Get a device preview screenshot image
[**get_device_preview_run_source_email**](DevicePreviewsControllerApi#get_device_preview_run_source_email) | **GET** /emails/device-previews/{runId}/source-email | Get the original email content for a device preview run
[**get_device_preview_runs**](DevicePreviewsControllerApi#get_device_preview_runs) | **GET** /emails/{emailId}/device-previews | List previous device preview runs for an email
[**get_device_preview_runs_for_account**](DevicePreviewsControllerApi#get_device_preview_runs_for_account) | **GET** /emails/device-previews | List previous device preview runs for account
[**get_device_preview_runs_for_account_offset_paginated**](DevicePreviewsControllerApi#get_device_preview_runs_for_account_offset_paginated) | **GET** /emails/device-previews/offset-paginated | List previous device preview runs for account in paginated form
[**get_device_preview_runs_offset_paginated**](DevicePreviewsControllerApi#get_device_preview_runs_offset_paginated) | **GET** /emails/{emailId}/device-previews/offset-paginated | List previous device preview runs for an email in paginated form
[**get_device_preview_share_links**](DevicePreviewsControllerApi#get_device_preview_share_links) | **GET** /emails/device-previews/{runId}/share-links | List share links for a device preview run
[**get_device_preview_shared_result**](DevicePreviewsControllerApi#get_device_preview_shared_result) | **GET** /emails/device-previews/share/{shareToken} | Get a public shared device preview result
[**get_device_preview_shared_result_screenshot**](DevicePreviewsControllerApi#get_device_preview_shared_result_screenshot) | **GET** /emails/device-previews/share/{shareToken}/screenshots/{screenshotId}/image | Get a public shared device preview screenshot image
[**get_device_preview_targets**](DevicePreviewsControllerApi#get_device_preview_targets) | **GET** /device-preview-targets | List device preview targets
[**move_device_preview_runs**](DevicePreviewsControllerApi#move_device_preview_runs) | **PUT** /emails/device-previews/folders/runs | Move device preview runs to a folder or Unfiled
[**rerun_device_preview_targets**](DevicePreviewsControllerApi#rerun_device_preview_targets) | **POST** /emails/device-previews/{runId}/targets/rerun | Rerun selected device preview targets in the same run
[**update_device_preview_email_domain_subdomain**](DevicePreviewsControllerApi#update_device_preview_email_domain_subdomain) | **PUT** /emails/device-previews/email-domain/subdomain | Update account device preview email subdomain
[**update_device_preview_feedback**](DevicePreviewsControllerApi#update_device_preview_feedback) | **PUT** /emails/device-previews/feedback/{feedbackId} | Update device preview feedback
[**update_device_preview_folder**](DevicePreviewsControllerApi#update_device_preview_folder) | **PUT** /emails/device-previews/folders/{folderId} | Rename or move a device preview folder
[**update_device_preview_profile**](DevicePreviewsControllerApi#update_device_preview_profile) | **PUT** /emails/device-previews/profiles/{profileId} | Update a device preview profile
[**update_device_preview_review_request**](DevicePreviewsControllerApi#update_device_preview_review_request) | **PUT** /emails/device-previews/{runId}/review/requests/{decisionId} | Dismiss or restore a request personally, resolve or reopen it for the team, or retry Slack sync
[**wait_for_device_preview_email_runs**](DevicePreviewsControllerApi#wait_for_device_preview_email_runs) | **GET** /emails/device-previews/email-runs/wait | Wait for device preview runs created from account email domains
[**wait_for_device_preview_email_submissions**](DevicePreviewsControllerApi#wait_for_device_preview_email_submissions) | **GET** /emails/device-previews/email-submissions/wait | Wait for received device preview email submissions
[**wait_for_device_preview_run**](DevicePreviewsControllerApi#wait_for_device_preview_run) | **GET** /emails/device-previews/{runId}/wait | Wait for device preview run to complete


# **cancel_device_preview_run**
> CancelDevicePreviewRunResult cancel_device_preview_run(run_id => $run_id, cancel_device_preview_run_options => $cancel_device_preview_run_options)

Cancel a running device preview run

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $run_id = null; # string | 
my $cancel_device_preview_run_options = MailSlurp::Object::CancelDevicePreviewRunOptions->new(); # CancelDevicePreviewRunOptions | 

eval { 
    my $result = $api_instance->cancel_device_preview_run(run_id => $run_id, cancel_device_preview_run_options => $cancel_device_preview_run_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->cancel_device_preview_run: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **run_id** | [**string**]()|  | 
 **cancel_device_preview_run_options** | [**CancelDevicePreviewRunOptions**](CancelDevicePreviewRunOptions)|  | [optional] 

### Return type

[**CancelDevicePreviewRunResult**](CancelDevicePreviewRunResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **create_device_preview_feedback**
> DevicePreviewFeedbackDto create_device_preview_feedback(create_device_preview_feedback_options => $create_device_preview_feedback_options)

Create device preview feedback

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $create_device_preview_feedback_options = MailSlurp::Object::CreateDevicePreviewFeedbackOptions->new(); # CreateDevicePreviewFeedbackOptions | 

eval { 
    my $result = $api_instance->create_device_preview_feedback(create_device_preview_feedback_options => $create_device_preview_feedback_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->create_device_preview_feedback: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_device_preview_feedback_options** | [**CreateDevicePreviewFeedbackOptions**](CreateDevicePreviewFeedbackOptions)|  | 

### Return type

[**DevicePreviewFeedbackDto**](DevicePreviewFeedbackDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **create_device_preview_folder**
> DevicePreviewFolderDto create_device_preview_folder(create_device_preview_folder_options => $create_device_preview_folder_options)

Create a device preview folder

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $create_device_preview_folder_options = MailSlurp::Object::CreateDevicePreviewFolderOptions->new(); # CreateDevicePreviewFolderOptions | 

eval { 
    my $result = $api_instance->create_device_preview_folder(create_device_preview_folder_options => $create_device_preview_folder_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->create_device_preview_folder: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_device_preview_folder_options** | [**CreateDevicePreviewFolderOptions**](CreateDevicePreviewFolderOptions)|  | 

### Return type

[**DevicePreviewFolderDto**](DevicePreviewFolderDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **create_device_preview_import_address**
> DevicePreviewIngestAddressDto create_device_preview_import_address(create_device_preview_ingest_address_options => $create_device_preview_ingest_address_options)

Create a temporary email address for device preview import

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $create_device_preview_ingest_address_options = MailSlurp::Object::CreateDevicePreviewIngestAddressOptions->new(); # CreateDevicePreviewIngestAddressOptions | 

eval { 
    my $result = $api_instance->create_device_preview_import_address(create_device_preview_ingest_address_options => $create_device_preview_ingest_address_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->create_device_preview_import_address: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_device_preview_ingest_address_options** | [**CreateDevicePreviewIngestAddressOptions**](CreateDevicePreviewIngestAddressOptions)|  | [optional] 

### Return type

[**DevicePreviewIngestAddressDto**](DevicePreviewIngestAddressDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **create_device_preview_inbox_list_run**
> CreateDevicePreviewRunResult create_device_preview_inbox_list_run(run_id => $run_id)

Capture the inbox list for a device preview run

Starts a new run of the same email on this run's finished email clients that can capture the inbox list. Only each inbox list capture that succeeds is charged, as one render; the clients' own renders are free. Returns the existing inbox list run for this run when one has not failed.

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $run_id = null; # string | 

eval { 
    my $result = $api_instance->create_device_preview_inbox_list_run(run_id => $run_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->create_device_preview_inbox_list_run: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **run_id** | [**string**]()|  | 

### Return type

[**CreateDevicePreviewRunResult**](CreateDevicePreviewRunResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **create_device_preview_profile**
> DevicePreviewProfileDto create_device_preview_profile(create_device_preview_profile_options => $create_device_preview_profile_options)

Create a device preview profile

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $create_device_preview_profile_options = MailSlurp::Object::CreateDevicePreviewProfileOptions->new(); # CreateDevicePreviewProfileOptions | 

eval { 
    my $result = $api_instance->create_device_preview_profile(create_device_preview_profile_options => $create_device_preview_profile_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->create_device_preview_profile: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_device_preview_profile_options** | [**CreateDevicePreviewProfileOptions**](CreateDevicePreviewProfileOptions)|  | 

### Return type

[**DevicePreviewProfileDto**](DevicePreviewProfileDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **create_device_preview_run**
> CreateDevicePreviewRunResult create_device_preview_run(email_id => $email_id, create_device_preview_options => $create_device_preview_options)

Create a new device preview run for an email

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | 
my $create_device_preview_options = MailSlurp::Object::CreateDevicePreviewOptions->new(); # CreateDevicePreviewOptions | 

eval { 
    my $result = $api_instance->create_device_preview_run(email_id => $email_id, create_device_preview_options => $create_device_preview_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->create_device_preview_run: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()|  | 
 **create_device_preview_options** | [**CreateDevicePreviewOptions**](CreateDevicePreviewOptions)|  | [optional] 

### Return type

[**CreateDevicePreviewRunResult**](CreateDevicePreviewRunResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **create_device_preview_run_from_file**
> CreateDevicePreviewRunResult create_device_preview_run_from_file(file => $file, subject => $subject, from => $from, to => $to, source_alias => $source_alias, external_id => $external_id, providers => $providers, all_targets => $all_targets, targets => $targets, email_audit => $email_audit, domain_monitor => $domain_monitor, sender_domain => $sender_domain, folder_id => $folder_id, capture_inbox_list => $capture_inbox_list)

Create a device preview run from an HTML, EML, or ZIP file

Uploads an HTML or RFC822 EML file, or a ZIP archive containing exactly one HTML or EML file. ZIP uploads are bounded by entry count, expanded size, and compression ratio.

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $file = "/path/to/file"; # string | An .html, .htm, or .eml file, or a .zip archive containing exactly one supported file.
my $subject = "subject_example"; # string | 
my $from = "from_example"; # string | 
my $to = "to_example"; # string | 
my $source_alias = "source_alias_example"; # string | 
my $external_id = "external_id_example"; # string | 
my $providers = [("null")]; # ARRAY[string] | Legacy web-provider keys to render.
my $all_targets = null; # boolean | Render every currently configured target.
my $targets = [("null")]; # ARRAY[string] | Device preview target keys to render.
my $email_audit = null; # boolean | 
my $domain_monitor = null; # boolean | 
my $sender_domain = "sender_domain_example"; # string | 
my $folder_id = null; # string | 
my $capture_inbox_list = null; # boolean | Also capture the email's row in the inbox list, before it is opened, on email clients that support it. Each inbox list capture that succeeds counts as one more render.

eval { 
    my $result = $api_instance->create_device_preview_run_from_file(file => $file, subject => $subject, from => $from, to => $to, source_alias => $source_alias, external_id => $external_id, providers => $providers, all_targets => $all_targets, targets => $targets, email_audit => $email_audit, domain_monitor => $domain_monitor, sender_domain => $sender_domain, folder_id => $folder_id, capture_inbox_list => $capture_inbox_list);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->create_device_preview_run_from_file: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **file** | **string****string**| An .html, .htm, or .eml file, or a .zip archive containing exactly one supported file. | 
 **subject** | **string**|  | [optional] 
 **from** | **string**|  | [optional] 
 **to** | **string**|  | [optional] 
 **source_alias** | **string**|  | [optional] 
 **external_id** | **string**|  | [optional] 
 **providers** | [**ARRAY[string]**](string)| Legacy web-provider keys to render. | [optional] 
 **all_targets** | **boolean**| Render every currently configured target. | [optional] 
 **targets** | [**ARRAY[string]**](string)| Device preview target keys to render. | [optional] 
 **email_audit** | **boolean**|  | [optional] 
 **domain_monitor** | **boolean**|  | [optional] 
 **sender_domain** | **string**|  | [optional] 
 **folder_id** | [**string**]()|  | [optional] 
 **capture_inbox_list** | **boolean**| Also capture the email&#39;s row in the inbox list, before it is opened, on email clients that support it. Each inbox list capture that succeeds counts as one more render. | [optional] 

### Return type

[**CreateDevicePreviewRunResult**](CreateDevicePreviewRunResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **create_device_preview_run_from_html_import**
> CreateDevicePreviewRunResult create_device_preview_run_from_html_import(create_device_preview_html_import_options => $create_device_preview_html_import_options)

Create a device preview run from HTML

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $create_device_preview_html_import_options = MailSlurp::Object::CreateDevicePreviewHtmlImportOptions->new(); # CreateDevicePreviewHtmlImportOptions | 

eval { 
    my $result = $api_instance->create_device_preview_run_from_html_import(create_device_preview_html_import_options => $create_device_preview_html_import_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->create_device_preview_run_from_html_import: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_device_preview_html_import_options** | [**CreateDevicePreviewHtmlImportOptions**](CreateDevicePreviewHtmlImportOptions)|  | 

### Return type

[**CreateDevicePreviewRunResult**](CreateDevicePreviewRunResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **create_device_preview_run_from_import**
> CreateDevicePreviewRunResult create_device_preview_run_from_import(create_device_preview_import_options => $create_device_preview_import_options)

Create a device preview run from imported raw MIME

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $create_device_preview_import_options = MailSlurp::Object::CreateDevicePreviewImportOptions->new(); # CreateDevicePreviewImportOptions | 

eval { 
    my $result = $api_instance->create_device_preview_run_from_import(create_device_preview_import_options => $create_device_preview_import_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->create_device_preview_run_from_import: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_device_preview_import_options** | [**CreateDevicePreviewImportOptions**](CreateDevicePreviewImportOptions)|  | 

### Return type

[**CreateDevicePreviewRunResult**](CreateDevicePreviewRunResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **create_device_preview_run_from_multipart_import**
> CreateDevicePreviewRunResult create_device_preview_run_from_multipart_import(file => $file, source_alias => $source_alias, external_id => $external_id, all_targets => $all_targets, targets => $targets, folder_id => $folder_id, capture_inbox_list => $capture_inbox_list)

Create a device preview run from multipart EML upload

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $file = "/path/to/file"; # string | 
my $source_alias = "source_alias_example"; # string | 
my $external_id = "external_id_example"; # string | 
my $all_targets = null; # boolean | Render every currently configured target.
my $targets = [("null")]; # ARRAY[string] | Device preview target keys to render.
my $folder_id = null; # string | 
my $capture_inbox_list = null; # boolean | Also capture the email's row in the inbox list, before it is opened, on email clients that support it. Each inbox list capture that succeeds counts as one more render.

eval { 
    my $result = $api_instance->create_device_preview_run_from_multipart_import(file => $file, source_alias => $source_alias, external_id => $external_id, all_targets => $all_targets, targets => $targets, folder_id => $folder_id, capture_inbox_list => $capture_inbox_list);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->create_device_preview_run_from_multipart_import: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **file** | **string****string**|  | 
 **source_alias** | **string**|  | [optional] 
 **external_id** | **string**|  | [optional] 
 **all_targets** | **boolean**| Render every currently configured target. | [optional] 
 **targets** | [**ARRAY[string]**](string)| Device preview target keys to render. | [optional] 
 **folder_id** | [**string**]()|  | [optional] 
 **capture_inbox_list** | **boolean**| Also capture the email&#39;s row in the inbox list, before it is opened, on email clients that support it. Each inbox list capture that succeeds counts as one more render. | [optional] 

### Return type

[**CreateDevicePreviewRunResult**](CreateDevicePreviewRunResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **create_device_preview_run_from_raw_import**
> CreateDevicePreviewRunResult create_device_preview_run_from_raw_import(source_alias => $source_alias, external_id => $external_id, all_targets => $all_targets, targets => $targets, folder_id => $folder_id, capture_inbox_list => $capture_inbox_list)

Create a device preview run from raw MIME bytes

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $source_alias = "source_alias_example"; # string | 
my $external_id = "external_id_example"; # string | 
my $all_targets = null; # boolean | Render every currently configured target.
my $targets = [("null")]; # ARRAY[string] | Device preview target keys to render.
my $folder_id = null; # string | 
my $capture_inbox_list = null; # boolean | Also capture the email's row in the inbox list, before it is opened, on email clients that support it. Each inbox list capture that succeeds counts as one more render.

eval { 
    my $result = $api_instance->create_device_preview_run_from_raw_import(source_alias => $source_alias, external_id => $external_id, all_targets => $all_targets, targets => $targets, folder_id => $folder_id, capture_inbox_list => $capture_inbox_list);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->create_device_preview_run_from_raw_import: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **source_alias** | **string**|  | [optional] 
 **external_id** | **string**|  | [optional] 
 **all_targets** | **boolean**| Render every currently configured target. | [optional] 
 **targets** | [**ARRAY[string]**](string)| Device preview target keys to render. | [optional] 
 **folder_id** | [**string**]()|  | [optional] 
 **capture_inbox_list** | **boolean**| Also capture the email&#39;s row in the inbox list, before it is opened, on email clients that support it. Each inbox list capture that succeeds counts as one more render. | [optional] 

### Return type

[**CreateDevicePreviewRunResult**](CreateDevicePreviewRunResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **create_device_preview_run_review_decision**
> DevicePreviewReviewDecisionDto create_device_preview_run_review_decision(run_id => $run_id, create_device_preview_review_decision_options => $create_device_preview_review_decision_options)

Approve a device preview run or request changes

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $run_id = null; # string | 
my $create_device_preview_review_decision_options = MailSlurp::Object::CreateDevicePreviewReviewDecisionOptions->new(); # CreateDevicePreviewReviewDecisionOptions | 

eval { 
    my $result = $api_instance->create_device_preview_run_review_decision(run_id => $run_id, create_device_preview_review_decision_options => $create_device_preview_review_decision_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->create_device_preview_run_review_decision: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **run_id** | [**string**]()|  | 
 **create_device_preview_review_decision_options** | [**CreateDevicePreviewReviewDecisionOptions**](CreateDevicePreviewReviewDecisionOptions)|  | 

### Return type

[**DevicePreviewReviewDecisionDto**](DevicePreviewReviewDecisionDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **create_device_preview_share_link**
> DevicePreviewShareLinkDto create_device_preview_share_link(run_id => $run_id, create_device_preview_share_link_options => $create_device_preview_share_link_options)

Create a share link for a device preview run

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $run_id = null; # string | 
my $create_device_preview_share_link_options = MailSlurp::Object::CreateDevicePreviewShareLinkOptions->new(); # CreateDevicePreviewShareLinkOptions | 

eval { 
    my $result = $api_instance->create_device_preview_share_link(run_id => $run_id, create_device_preview_share_link_options => $create_device_preview_share_link_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->create_device_preview_share_link: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **run_id** | [**string**]()|  | 
 **create_device_preview_share_link_options** | [**CreateDevicePreviewShareLinkOptions**](CreateDevicePreviewShareLinkOptions)|  | [optional] 

### Return type

[**DevicePreviewShareLinkDto**](DevicePreviewShareLinkDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **delete_device_preview_folder**
> DeleteDevicePreviewFolderResult delete_device_preview_folder(folder_id => $folder_id)

Delete a folder, preserving renders and child folders

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $folder_id = null; # string | 

eval { 
    my $result = $api_instance->delete_device_preview_folder(folder_id => $folder_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->delete_device_preview_folder: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **folder_id** | [**string**]()|  | 

### Return type

[**DeleteDevicePreviewFolderResult**](DeleteDevicePreviewFolderResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **delete_device_preview_profile**
> DeleteDevicePreviewProfileResult delete_device_preview_profile(profile_id => $profile_id)

Delete a device preview profile

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $profile_id = null; # string | 

eval { 
    my $result = $api_instance->delete_device_preview_profile(profile_id => $profile_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->delete_device_preview_profile: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **profile_id** | [**string**]()|  | 

### Return type

[**DeleteDevicePreviewProfileResult**](DeleteDevicePreviewProfileResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **delete_device_preview_run**
> DeleteDevicePreviewRunResult delete_device_preview_run(run_id => $run_id)

Delete local device preview run data

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $run_id = null; # string | 

eval { 
    my $result = $api_instance->delete_device_preview_run(run_id => $run_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->delete_device_preview_run: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **run_id** | [**string**]()|  | 

### Return type

[**DeleteDevicePreviewRunResult**](DeleteDevicePreviewRunResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **delete_device_preview_share_link**
> DeleteDevicePreviewShareLinkResult delete_device_preview_share_link(share_link_id => $share_link_id)

Revoke a device preview share link

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $share_link_id = null; # string | 

eval { 
    my $result = $api_instance->delete_device_preview_share_link(share_link_id => $share_link_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->delete_device_preview_share_link: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **share_link_id** | [**string**]()|  | 

### Return type

[**DeleteDevicePreviewShareLinkResult**](DeleteDevicePreviewShareLinkResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **download_device_preview_email_submission_source_email**
> string download_device_preview_email_submission_source_email(submission_id => $submission_id)

Download the original RFC822 email for a device preview submission

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $submission_id = null; # string | 

eval { 
    my $result = $api_instance->download_device_preview_email_submission_source_email(submission_id => $submission_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->download_device_preview_email_submission_source_email: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **submission_id** | [**string**]()|  | 

### Return type

**string**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: message/rfc822

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **download_device_preview_run_source_email**
> string download_device_preview_run_source_email(run_id => $run_id)

Download the original RFC822 email for a device preview run

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $run_id = null; # string | 

eval { 
    my $result = $api_instance->download_device_preview_run_source_email(run_id => $run_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->download_device_preview_run_source_email: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **run_id** | [**string**]()|  | 

### Return type

**string**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: message/rfc822

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **ensure_device_preview_run**
> CreateDevicePreviewRunResult ensure_device_preview_run(email_id => $email_id, create_device_preview_options => $create_device_preview_options)

Return active run for email or create one when none exists

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | 
my $create_device_preview_options = MailSlurp::Object::CreateDevicePreviewOptions->new(); # CreateDevicePreviewOptions | 

eval { 
    my $result = $api_instance->ensure_device_preview_run(email_id => $email_id, create_device_preview_options => $create_device_preview_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->ensure_device_preview_run: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()|  | 
 **create_device_preview_options** | [**CreateDevicePreviewOptions**](CreateDevicePreviewOptions)|  | [optional] 

### Return type

[**CreateDevicePreviewRunResult**](CreateDevicePreviewRunResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_device_preview_email_domain_or_create**
> DevicePreviewAccountSettingsDto get_device_preview_email_domain_or_create()

Return account device preview email domain setup or create one

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);


eval { 
    my $result = $api_instance->get_device_preview_email_domain_or_create();
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->get_device_preview_email_domain_or_create: $@\n";
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**DevicePreviewAccountSettingsDto**](DevicePreviewAccountSettingsDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_device_preview_email_runs**
> ARRAY[DevicePreviewRunDto] get_device_preview_email_runs(since => $since, email_domain_id => $email_domain_id, profile_id => $profile_id, local_part => $local_part, limit => $limit, hydrate_thumbnail => $hydrate_thumbnail)

List device preview runs created from account email domains

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $since = DateTime->from_epoch(epoch => str2time('null')); # DateTime | 
my $email_domain_id = null; # string | 
my $profile_id = null; # string | 
my $local_part = "local_part_example"; # string | 
my $limit = 20; # int | 
my $hydrate_thumbnail = false; # boolean | Hydrate each returned run with a nullable primary screenshot thumbnail URL.

eval { 
    my $result = $api_instance->get_device_preview_email_runs(since => $since, email_domain_id => $email_domain_id, profile_id => $profile_id, local_part => $local_part, limit => $limit, hydrate_thumbnail => $hydrate_thumbnail);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->get_device_preview_email_runs: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **since** | **DateTime**|  | 
 **email_domain_id** | [**string**]()|  | [optional] 
 **profile_id** | [**string**]()|  | [optional] 
 **local_part** | **string**|  | [optional] 
 **limit** | **int**|  | [optional] [default to 20]
 **hydrate_thumbnail** | **boolean**| Hydrate each returned run with a nullable primary screenshot thumbnail URL. | [optional] [default to false]

### Return type

[**ARRAY[DevicePreviewRunDto]**](DevicePreviewRunDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_device_preview_email_submission_source_email**
> DevicePreviewSourceEmailDto get_device_preview_email_submission_source_email(submission_id => $submission_id)

Get the original email content for a device preview submission

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $submission_id = null; # string | 

eval { 
    my $result = $api_instance->get_device_preview_email_submission_source_email(submission_id => $submission_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->get_device_preview_email_submission_source_email: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **submission_id** | [**string**]()|  | 

### Return type

[**DevicePreviewSourceEmailDto**](DevicePreviewSourceEmailDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_device_preview_email_submissions**
> ARRAY[DevicePreviewEmailSubmissionDto] get_device_preview_email_submissions(since => $since, email_domain_id => $email_domain_id, profile_id => $profile_id, local_part => $local_part, limit => $limit, recipient_email_address => $recipient_email_address)

List received device preview email submissions

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $since = DateTime->from_epoch(epoch => str2time('null')); # DateTime | 
my $email_domain_id = null; # string | 
my $profile_id = null; # string | 
my $local_part = "local_part_example"; # string | 
my $limit = 20; # int | 
my $recipient_email_address = "recipient_email_address_example"; # string | 

eval { 
    my $result = $api_instance->get_device_preview_email_submissions(since => $since, email_domain_id => $email_domain_id, profile_id => $profile_id, local_part => $local_part, limit => $limit, recipient_email_address => $recipient_email_address);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->get_device_preview_email_submissions: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **since** | **DateTime**|  | 
 **email_domain_id** | [**string**]()|  | [optional] 
 **profile_id** | [**string**]()|  | [optional] 
 **local_part** | **string**|  | [optional] 
 **limit** | **int**|  | [optional] [default to 20]
 **recipient_email_address** | **string**|  | [optional] 

### Return type

[**ARRAY[DevicePreviewEmailSubmissionDto]**](DevicePreviewEmailSubmissionDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_device_preview_feedback**
> DevicePreviewFeedbackDto get_device_preview_feedback(feedback_id => $feedback_id)

Get a single device preview feedback item

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $feedback_id = null; # string | 

eval { 
    my $result = $api_instance->get_device_preview_feedback(feedback_id => $feedback_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->get_device_preview_feedback: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **feedback_id** | [**string**]()|  | 

### Return type

[**DevicePreviewFeedbackDto**](DevicePreviewFeedbackDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_device_preview_feedback_items**
> DevicePreviewFeedbackListDto get_device_preview_feedback_items(page => $page, size => $size, source => $source, run_id => $run_id, status => $status, provider => $provider, category => $category, search => $search)

List device preview feedback

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $page = 56; # int | 
my $size = 56; # int | 
my $source = "source_example"; # string | 
my $run_id = null; # string | 
my $status = "status_example"; # string | 
my $provider = "provider_example"; # string | 
my $category = "category_example"; # string | 
my $search = "search_example"; # string | 

eval { 
    my $result = $api_instance->get_device_preview_feedback_items(page => $page, size => $size, source => $source, run_id => $run_id, status => $status, provider => $provider, category => $category, search => $search);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->get_device_preview_feedback_items: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**|  | [optional] 
 **size** | **int**|  | [optional] 
 **source** | **string**|  | [optional] 
 **run_id** | [**string**]()|  | [optional] 
 **status** | **string**|  | [optional] 
 **provider** | **string**|  | [optional] 
 **category** | **string**|  | [optional] 
 **search** | **string**|  | [optional] 

### Return type

[**DevicePreviewFeedbackListDto**](DevicePreviewFeedbackListDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_device_preview_folder**
> DevicePreviewFolderDto get_device_preview_folder(folder_id => $folder_id)

Get a device preview folder

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $folder_id = null; # string | 

eval { 
    my $result = $api_instance->get_device_preview_folder(folder_id => $folder_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->get_device_preview_folder: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **folder_id** | [**string**]()|  | 

### Return type

[**DevicePreviewFolderDto**](DevicePreviewFolderDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_device_preview_folders**
> ARRAY[DevicePreviewFolderDto] get_device_preview_folders()

List device preview folders

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);


eval { 
    my $result = $api_instance->get_device_preview_folders();
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->get_device_preview_folders: $@\n";
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**ARRAY[DevicePreviewFolderDto]**](DevicePreviewFolderDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_device_preview_import_address**
> DevicePreviewIngestAddressDto get_device_preview_import_address(session_id => $session_id)

Get temporary device preview import address status

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $session_id = null; # string | 

eval { 
    my $result = $api_instance->get_device_preview_import_address(session_id => $session_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->get_device_preview_import_address: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **session_id** | [**string**]()|  | 

### Return type

[**DevicePreviewIngestAddressDto**](DevicePreviewIngestAddressDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_device_preview_native_target_availability**
> DevicePreviewNativeTargetAvailabilityListDto get_device_preview_native_target_availability()

Get native device preview target availability

Returns live native device preview target availability for authenticated API clients, including worker health, queue, timeout, and status fields. Use `/device-preview-targets` when you need the stable catalog without transient availability data.

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);


eval { 
    my $result = $api_instance->get_device_preview_native_target_availability();
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->get_device_preview_native_target_availability: $@\n";
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**DevicePreviewNativeTargetAvailabilityListDto**](DevicePreviewNativeTargetAvailabilityListDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_device_preview_profile**
> DevicePreviewProfileDto get_device_preview_profile(profile_id => $profile_id)

Get a device preview profile

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $profile_id = null; # string | 

eval { 
    my $result = $api_instance->get_device_preview_profile(profile_id => $profile_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->get_device_preview_profile: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **profile_id** | [**string**]()|  | 

### Return type

[**DevicePreviewProfileDto**](DevicePreviewProfileDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_device_preview_profiles**
> ARRAY[DevicePreviewProfileDto] get_device_preview_profiles()

List device preview profiles

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);


eval { 
    my $result = $api_instance->get_device_preview_profiles();
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->get_device_preview_profiles: $@\n";
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**ARRAY[DevicePreviewProfileDto]**](DevicePreviewProfileDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_device_preview_run**
> DevicePreviewRunDto get_device_preview_run(run_id => $run_id)

Get device preview run status

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $run_id = null; # string | 

eval { 
    my $result = $api_instance->get_device_preview_run(run_id => $run_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->get_device_preview_run: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **run_id** | [**string**]()|  | 

### Return type

[**DevicePreviewRunDto**](DevicePreviewRunDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_device_preview_run_provider_progress**
> DevicePreviewProviderProgressDto get_device_preview_run_provider_progress(run_id => $run_id, provider => $provider)

Get provider-level progress for a device preview run

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $run_id = null; # string | 
my $provider = "provider_example"; # string | 

eval { 
    my $result = $api_instance->get_device_preview_run_provider_progress(run_id => $run_id, provider => $provider);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->get_device_preview_run_provider_progress: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **run_id** | [**string**]()|  | 
 **provider** | **string**|  | 

### Return type

[**DevicePreviewProviderProgressDto**](DevicePreviewProviderProgressDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_device_preview_run_results**
> DevicePreviewRunResultsDto get_device_preview_run_results(run_id => $run_id)

Get device preview run results

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $run_id = null; # string | 

eval { 
    my $result = $api_instance->get_device_preview_run_results(run_id => $run_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->get_device_preview_run_results: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **run_id** | [**string**]()|  | 

### Return type

[**DevicePreviewRunResultsDto**](DevicePreviewRunResultsDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_device_preview_run_review**
> DevicePreviewReviewSummaryDto get_device_preview_run_review(run_id => $run_id)

Get the review status and decision history of a device preview run

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $run_id = null; # string | 

eval { 
    my $result = $api_instance->get_device_preview_run_review(run_id => $run_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->get_device_preview_run_review: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **run_id** | [**string**]()|  | 

### Return type

[**DevicePreviewReviewSummaryDto**](DevicePreviewReviewSummaryDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_device_preview_run_screenshot**
> string get_device_preview_run_screenshot(run_id => $run_id, screenshot_id => $screenshot_id)

Get a device preview screenshot image

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $run_id = null; # string | 
my $screenshot_id = null; # string | 

eval { 
    my $result = $api_instance->get_device_preview_run_screenshot(run_id => $run_id, screenshot_id => $screenshot_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->get_device_preview_run_screenshot: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **run_id** | [**string**]()|  | 
 **screenshot_id** | [**string**]()|  | 

### Return type

**string**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_device_preview_run_source_email**
> DevicePreviewSourceEmailDto get_device_preview_run_source_email(run_id => $run_id)

Get the original email content for a device preview run

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $run_id = null; # string | 

eval { 
    my $result = $api_instance->get_device_preview_run_source_email(run_id => $run_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->get_device_preview_run_source_email: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **run_id** | [**string**]()|  | 

### Return type

[**DevicePreviewSourceEmailDto**](DevicePreviewSourceEmailDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_device_preview_runs**
> ARRAY[DevicePreviewRunDto] get_device_preview_runs(email_id => $email_id, limit => $limit, hydrate_thumbnail => $hydrate_thumbnail)

List previous device preview runs for an email

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | 
my $limit = 50; # int | 
my $hydrate_thumbnail = false; # boolean | Hydrate each returned run with a nullable primary screenshot thumbnail URL.

eval { 
    my $result = $api_instance->get_device_preview_runs(email_id => $email_id, limit => $limit, hydrate_thumbnail => $hydrate_thumbnail);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->get_device_preview_runs: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()|  | 
 **limit** | **int**|  | [optional] [default to 50]
 **hydrate_thumbnail** | **boolean**| Hydrate each returned run with a nullable primary screenshot thumbnail URL. | [optional] [default to false]

### Return type

[**ARRAY[DevicePreviewRunDto]**](DevicePreviewRunDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_device_preview_runs_for_account**
> ARRAY[DevicePreviewRunDto] get_device_preview_runs_for_account(limit => $limit, hydrate_thumbnail => $hydrate_thumbnail)

List previous device preview runs for account

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $limit = 50; # int | 
my $hydrate_thumbnail = false; # boolean | Hydrate each returned run with a nullable primary screenshot thumbnail URL.

eval { 
    my $result = $api_instance->get_device_preview_runs_for_account(limit => $limit, hydrate_thumbnail => $hydrate_thumbnail);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->get_device_preview_runs_for_account: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **int**|  | [optional] [default to 50]
 **hydrate_thumbnail** | **boolean**| Hydrate each returned run with a nullable primary screenshot thumbnail URL. | [optional] [default to false]

### Return type

[**ARRAY[DevicePreviewRunDto]**](DevicePreviewRunDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_device_preview_runs_for_account_offset_paginated**
> PageDevicePreviewRunProjection get_device_preview_runs_for_account_offset_paginated(page => $page, size => $size, sort => $sort, hydrate_thumbnail => $hydrate_thumbnail, folder_id => $folder_id, unfiled_only => $unfiled_only, email_id => $email_id)

List previous device preview runs for account in paginated form

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $page = 0; # int | Optional page index in list pagination
my $size = 20; # int | Optional page size for paginated result list.
my $sort = 'DESC'; # string | Optional createdAt sort direction ASC or DESC
my $hydrate_thumbnail = false; # boolean | Hydrate each returned run with a nullable primary screenshot thumbnail URL.
my $folder_id = null; # string | 
my $unfiled_only = false; # boolean | 
my $email_id = null; # string | 

eval { 
    my $result = $api_instance->get_device_preview_runs_for_account_offset_paginated(page => $page, size => $size, sort => $sort, hydrate_thumbnail => $hydrate_thumbnail, folder_id => $folder_id, unfiled_only => $unfiled_only, email_id => $email_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->get_device_preview_runs_for_account_offset_paginated: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**| Optional page index in list pagination | [optional] [default to 0]
 **size** | **int**| Optional page size for paginated result list. | [optional] [default to 20]
 **sort** | **string**| Optional createdAt sort direction ASC or DESC | [optional] [default to &#39;DESC&#39;]
 **hydrate_thumbnail** | **boolean**| Hydrate each returned run with a nullable primary screenshot thumbnail URL. | [optional] [default to false]
 **folder_id** | [**string**]()|  | [optional] 
 **unfiled_only** | **boolean**|  | [optional] [default to false]
 **email_id** | [**string**]()|  | [optional] 

### Return type

[**PageDevicePreviewRunProjection**](PageDevicePreviewRunProjection)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_device_preview_runs_offset_paginated**
> PageDevicePreviewRunProjection get_device_preview_runs_offset_paginated(email_id => $email_id, page => $page, size => $size, sort => $sort, hydrate_thumbnail => $hydrate_thumbnail)

List previous device preview runs for an email in paginated form

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $email_id = null; # string | 
my $page = 0; # int | Optional page index in list pagination
my $size = 20; # int | Optional page size for paginated result list.
my $sort = 'DESC'; # string | Optional createdAt sort direction ASC or DESC
my $hydrate_thumbnail = false; # boolean | Hydrate each returned run with a nullable primary screenshot thumbnail URL.

eval { 
    my $result = $api_instance->get_device_preview_runs_offset_paginated(email_id => $email_id, page => $page, size => $size, sort => $sort, hydrate_thumbnail => $hydrate_thumbnail);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->get_device_preview_runs_offset_paginated: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **email_id** | [**string**]()|  | 
 **page** | **int**| Optional page index in list pagination | [optional] [default to 0]
 **size** | **int**| Optional page size for paginated result list. | [optional] [default to 20]
 **sort** | **string**| Optional createdAt sort direction ASC or DESC | [optional] [default to &#39;DESC&#39;]
 **hydrate_thumbnail** | **boolean**| Hydrate each returned run with a nullable primary screenshot thumbnail URL. | [optional] [default to false]

### Return type

[**PageDevicePreviewRunProjection**](PageDevicePreviewRunProjection)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_device_preview_share_links**
> ARRAY[DevicePreviewShareLinkDto] get_device_preview_share_links(run_id => $run_id)

List share links for a device preview run

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $run_id = null; # string | 

eval { 
    my $result = $api_instance->get_device_preview_share_links(run_id => $run_id);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->get_device_preview_share_links: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **run_id** | [**string**]()|  | 

### Return type

[**ARRAY[DevicePreviewShareLinkDto]**](DevicePreviewShareLinkDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_device_preview_shared_result**
> DevicePreviewSharedResultDto get_device_preview_shared_result(share_token => $share_token)

Get a public shared device preview result

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $share_token = "share_token_example"; # string | 

eval { 
    my $result = $api_instance->get_device_preview_shared_result(share_token => $share_token);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->get_device_preview_shared_result: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **share_token** | **string**|  | 

### Return type

[**DevicePreviewSharedResultDto**](DevicePreviewSharedResultDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_device_preview_shared_result_screenshot**
> string get_device_preview_shared_result_screenshot(share_token => $share_token, screenshot_id => $screenshot_id, variant => $variant)

Get a public shared device preview screenshot image

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $share_token = "share_token_example"; # string | 
my $screenshot_id = null; # string | 
my $variant = "variant_example"; # string | Optional size variant. `card` fits the image within 1024x1024 pixels and 1 MB for chat app cards such as Microsoft Teams; `wide` is the same size limit framed as 4:3 for Slack carousel cards.

eval { 
    my $result = $api_instance->get_device_preview_shared_result_screenshot(share_token => $share_token, screenshot_id => $screenshot_id, variant => $variant);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->get_device_preview_shared_result_screenshot: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **share_token** | **string**|  | 
 **screenshot_id** | [**string**]()|  | 
 **variant** | **string**| Optional size variant. &#x60;card&#x60; fits the image within 1024x1024 pixels and 1 MB for chat app cards such as Microsoft Teams; &#x60;wide&#x60; is the same size limit framed as 4:3 for Slack carousel cards. | [optional] 

### Return type

**string**

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **get_device_preview_targets**
> DevicePreviewNativeTargetListDto get_device_preview_targets()

List device preview targets

Returns visible native device preview target metadata without worker availability, queue, or health fields.

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);


eval { 
    my $result = $api_instance->get_device_preview_targets();
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->get_device_preview_targets: $@\n";
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**DevicePreviewNativeTargetListDto**](DevicePreviewNativeTargetListDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **move_device_preview_runs**
> MoveDevicePreviewRunsResult move_device_preview_runs(move_device_preview_runs_options => $move_device_preview_runs_options)

Move device preview runs to a folder or Unfiled

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $move_device_preview_runs_options = MailSlurp::Object::MoveDevicePreviewRunsOptions->new(); # MoveDevicePreviewRunsOptions | 

eval { 
    my $result = $api_instance->move_device_preview_runs(move_device_preview_runs_options => $move_device_preview_runs_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->move_device_preview_runs: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **move_device_preview_runs_options** | [**MoveDevicePreviewRunsOptions**](MoveDevicePreviewRunsOptions)|  | 

### Return type

[**MoveDevicePreviewRunsResult**](MoveDevicePreviewRunsResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **rerun_device_preview_targets**
> RerunDevicePreviewTargetsResult rerun_device_preview_targets(run_id => $run_id, rerun_device_preview_targets_options => $rerun_device_preview_targets_options)

Rerun selected device preview targets in the same run

Set failedOnly=false to rerun a successful target. Successful targets consume their configured credit cost again.

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $run_id = null; # string | 
my $rerun_device_preview_targets_options = MailSlurp::Object::RerunDevicePreviewTargetsOptions->new(); # RerunDevicePreviewTargetsOptions | 

eval { 
    my $result = $api_instance->rerun_device_preview_targets(run_id => $run_id, rerun_device_preview_targets_options => $rerun_device_preview_targets_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->rerun_device_preview_targets: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **run_id** | [**string**]()|  | 
 **rerun_device_preview_targets_options** | [**RerunDevicePreviewTargetsOptions**](RerunDevicePreviewTargetsOptions)|  | 

### Return type

[**RerunDevicePreviewTargetsResult**](RerunDevicePreviewTargetsResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **update_device_preview_email_domain_subdomain**
> DevicePreviewAccountSettingsDto update_device_preview_email_domain_subdomain(update_device_preview_ingest_domain_options => $update_device_preview_ingest_domain_options)

Update account device preview email subdomain

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $update_device_preview_ingest_domain_options = MailSlurp::Object::UpdateDevicePreviewIngestDomainOptions->new(); # UpdateDevicePreviewIngestDomainOptions | 

eval { 
    my $result = $api_instance->update_device_preview_email_domain_subdomain(update_device_preview_ingest_domain_options => $update_device_preview_ingest_domain_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->update_device_preview_email_domain_subdomain: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **update_device_preview_ingest_domain_options** | [**UpdateDevicePreviewIngestDomainOptions**](UpdateDevicePreviewIngestDomainOptions)|  | 

### Return type

[**DevicePreviewAccountSettingsDto**](DevicePreviewAccountSettingsDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **update_device_preview_feedback**
> DevicePreviewFeedbackDto update_device_preview_feedback(feedback_id => $feedback_id, update_device_preview_feedback_options => $update_device_preview_feedback_options)

Update device preview feedback

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $feedback_id = null; # string | 
my $update_device_preview_feedback_options = MailSlurp::Object::UpdateDevicePreviewFeedbackOptions->new(); # UpdateDevicePreviewFeedbackOptions | 

eval { 
    my $result = $api_instance->update_device_preview_feedback(feedback_id => $feedback_id, update_device_preview_feedback_options => $update_device_preview_feedback_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->update_device_preview_feedback: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **feedback_id** | [**string**]()|  | 
 **update_device_preview_feedback_options** | [**UpdateDevicePreviewFeedbackOptions**](UpdateDevicePreviewFeedbackOptions)|  | 

### Return type

[**DevicePreviewFeedbackDto**](DevicePreviewFeedbackDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **update_device_preview_folder**
> DevicePreviewFolderDto update_device_preview_folder(folder_id => $folder_id, update_device_preview_folder_options => $update_device_preview_folder_options)

Rename or move a device preview folder

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $folder_id = null; # string | 
my $update_device_preview_folder_options = MailSlurp::Object::UpdateDevicePreviewFolderOptions->new(); # UpdateDevicePreviewFolderOptions | 

eval { 
    my $result = $api_instance->update_device_preview_folder(folder_id => $folder_id, update_device_preview_folder_options => $update_device_preview_folder_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->update_device_preview_folder: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **folder_id** | [**string**]()|  | 
 **update_device_preview_folder_options** | [**UpdateDevicePreviewFolderOptions**](UpdateDevicePreviewFolderOptions)|  | 

### Return type

[**DevicePreviewFolderDto**](DevicePreviewFolderDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **update_device_preview_profile**
> DevicePreviewProfileDto update_device_preview_profile(profile_id => $profile_id, update_device_preview_profile_options => $update_device_preview_profile_options)

Update a device preview profile

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $profile_id = null; # string | 
my $update_device_preview_profile_options = MailSlurp::Object::UpdateDevicePreviewProfileOptions->new(); # UpdateDevicePreviewProfileOptions | 

eval { 
    my $result = $api_instance->update_device_preview_profile(profile_id => $profile_id, update_device_preview_profile_options => $update_device_preview_profile_options);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->update_device_preview_profile: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **profile_id** | [**string**]()|  | 
 **update_device_preview_profile_options** | [**UpdateDevicePreviewProfileOptions**](UpdateDevicePreviewProfileOptions)|  | 

### Return type

[**DevicePreviewProfileDto**](DevicePreviewProfileDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **update_device_preview_review_request**
> DevicePreviewReviewSummaryDto update_device_preview_review_request(run_id => $run_id, decision_id => $decision_id, action => $action)

Dismiss or restore a request personally, resolve or reopen it for the team, or retry Slack sync

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $run_id = null; # string | 
my $decision_id = null; # string | 
my $action = "action_example"; # string | 

eval { 
    my $result = $api_instance->update_device_preview_review_request(run_id => $run_id, decision_id => $decision_id, action => $action);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->update_device_preview_review_request: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **run_id** | [**string**]()|  | 
 **decision_id** | [**string**]()|  | 
 **action** | **string**|  | 

### Return type

[**DevicePreviewReviewSummaryDto**](DevicePreviewReviewSummaryDto)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **wait_for_device_preview_email_runs**
> DevicePreviewIngestRunWaitResult wait_for_device_preview_email_runs(since => $since, email_domain_id => $email_domain_id, profile_id => $profile_id, local_part => $local_part, limit => $limit, timeout_millis => $timeout_millis, poll_interval_millis => $poll_interval_millis, hydrate_thumbnail => $hydrate_thumbnail)

Wait for device preview runs created from account email domains

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $since = DateTime->from_epoch(epoch => str2time('null')); # DateTime | 
my $email_domain_id = null; # string | 
my $profile_id = null; # string | 
my $local_part = "local_part_example"; # string | 
my $limit = 20; # int | 
my $timeout_millis = 25000; # int | 
my $poll_interval_millis = 1000; # int | 
my $hydrate_thumbnail = false; # boolean | Hydrate each returned run with a nullable primary screenshot thumbnail URL.

eval { 
    my $result = $api_instance->wait_for_device_preview_email_runs(since => $since, email_domain_id => $email_domain_id, profile_id => $profile_id, local_part => $local_part, limit => $limit, timeout_millis => $timeout_millis, poll_interval_millis => $poll_interval_millis, hydrate_thumbnail => $hydrate_thumbnail);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->wait_for_device_preview_email_runs: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **since** | **DateTime**|  | 
 **email_domain_id** | [**string**]()|  | [optional] 
 **profile_id** | [**string**]()|  | [optional] 
 **local_part** | **string**|  | [optional] 
 **limit** | **int**|  | [optional] [default to 20]
 **timeout_millis** | **int**|  | [optional] [default to 25000]
 **poll_interval_millis** | **int**|  | [optional] [default to 1000]
 **hydrate_thumbnail** | **boolean**| Hydrate each returned run with a nullable primary screenshot thumbnail URL. | [optional] [default to false]

### Return type

[**DevicePreviewIngestRunWaitResult**](DevicePreviewIngestRunWaitResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **wait_for_device_preview_email_submissions**
> DevicePreviewEmailSubmissionWaitResult wait_for_device_preview_email_submissions(since => $since, email_domain_id => $email_domain_id, profile_id => $profile_id, local_part => $local_part, limit => $limit, timeout_millis => $timeout_millis, poll_interval_millis => $poll_interval_millis, recipient_email_address => $recipient_email_address)

Wait for received device preview email submissions

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $since = DateTime->from_epoch(epoch => str2time('null')); # DateTime | 
my $email_domain_id = null; # string | 
my $profile_id = null; # string | 
my $local_part = "local_part_example"; # string | 
my $limit = 20; # int | 
my $timeout_millis = 25000; # int | 
my $poll_interval_millis = 1000; # int | 
my $recipient_email_address = "recipient_email_address_example"; # string | 

eval { 
    my $result = $api_instance->wait_for_device_preview_email_submissions(since => $since, email_domain_id => $email_domain_id, profile_id => $profile_id, local_part => $local_part, limit => $limit, timeout_millis => $timeout_millis, poll_interval_millis => $poll_interval_millis, recipient_email_address => $recipient_email_address);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->wait_for_device_preview_email_submissions: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **since** | **DateTime**|  | 
 **email_domain_id** | [**string**]()|  | [optional] 
 **profile_id** | [**string**]()|  | [optional] 
 **local_part** | **string**|  | [optional] 
 **limit** | **int**|  | [optional] [default to 20]
 **timeout_millis** | **int**|  | [optional] [default to 25000]
 **poll_interval_millis** | **int**|  | [optional] [default to 1000]
 **recipient_email_address** | **string**|  | [optional] 

### Return type

[**DevicePreviewEmailSubmissionWaitResult**](DevicePreviewEmailSubmissionWaitResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)

# **wait_for_device_preview_run**
> DevicePreviewRunWaitResult wait_for_device_preview_run(run_id => $run_id, timeout_millis => $timeout_millis, poll_interval_millis => $poll_interval_millis)

Wait for device preview run to complete

### Example 
```perl
use Data::Dumper;
use MailSlurp::DevicePreviewsControllerApi;
my $api_instance = MailSlurp::DevicePreviewsControllerApi->new(

    # Configure API key authorization: API_KEY
    api_key => {'x-api-key' => 'YOUR_API_KEY'},
    # uncomment below to setup prefix (e.g. Bearer) for API key, if needed
    #api_key_prefix => {'x-api-key' => 'Bearer'},
);

my $run_id = null; # string | 
my $timeout_millis = 25000; # int | 
my $poll_interval_millis = 1000; # int | 

eval { 
    my $result = $api_instance->wait_for_device_preview_run(run_id => $run_id, timeout_millis => $timeout_millis, poll_interval_millis => $poll_interval_millis);
    print Dumper($result);
};
if ($@) {
    warn "Exception when calling DevicePreviewsControllerApi->wait_for_device_preview_run: $@\n";
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **run_id** | [**string**]()|  | 
 **timeout_millis** | **int**|  | [optional] [default to 25000]
 **poll_interval_millis** | **int**|  | [optional] [default to 1000]

### Return type

[**DevicePreviewRunWaitResult**](DevicePreviewRunWaitResult)

### Authorization

[API_KEY](../README#API_KEY)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: */*

[[Back to top]](#) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to Model list]](../README#documentation-for-models) [[Back to README]](../README)


# MailSlurp::Object::AccountDto

## Load the model package
```perl
use MailSlurp::Object::AccountDto;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**user** | [**UserDto**](UserDto) |  | 
**subscription** | [**SubscriptionDto**](SubscriptionDto) |  | [optional] 
**addons** | **ARRAY[string]** |  | [optional] 
**intercom_hash** | **string** | disabled | [optional] 
**churnkey_hash** | **string** | disabled | [optional] 
**current_period** | [**CurrentPeriodDto**](CurrentPeriodDto) |  | 
**requires_verification** | **boolean** |  | 
**required_verification_types** | **ARRAY[string]** |  | [optional] 
**default_currency** | **string** |  | 
**default_schedule** | **string** |  | 
**has_bad_subscription_item_statuses** | **boolean** |  | [optional] 
**trials_enabled** | **boolean** |  | 
**has_any_active_trial_subscription** | **boolean** |  | 
**can_end_trial** | **boolean** |  | 
**free_account_expires_in_days** | **int** |  | [optional] 
**free_account_expired** | **boolean** |  | 
**free_account_evaluation_denied** | **boolean** |  | 
**free_account_evaluation_denied_reason** | **string** |  | [optional] 
**free_account_evaluation_denied_allow_trial** | **boolean** |  | 
**free_account_mode** | **string** |  | 
**requires_terms_and_conditions_agreement** | **boolean** |  | [optional] 
**enforce_sending_agreement** | **boolean** |  | 
**admin_send_pause** | [**AdminSendPauseDto**](AdminSendPauseDto) |  | [optional] 
**organization_name** | **string** |  | [optional] 
**organization_slug** | **string** |  | [optional] 
**organization_brand_color** | **string** |  | [optional] 
**organization_logo_url** | **string** |  | [optional] 
**user_permission_role** | **string** |  | [optional] 
**environment_accounts** | [**EnvironmentAccountsDto**](EnvironmentAccountsDto) |  | [optional] 
**domain_plan_quantity** | **int** |  | 
**assigned_domain_count** | **int** |  | 
**effective_domain_limit** | **int** |  | [optional] 
**requires_dashboard_onboarding_v2** | **boolean** |  | 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



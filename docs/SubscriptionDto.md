# MailSlurp::Object::SubscriptionDto

## Load the model package
```perl
use MailSlurp::Object::SubscriptionDto;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  | [optional] 
**user_id** | **string** |  | 
**customer_id** | **string** |  | [optional] 
**subscription_id** | **string** |  | [optional] 
**currency** | **string** |  | [optional] 
**cost** | **int** |  | [optional] 
**is_decimal_less** | **boolean** |  | 
**subscription_type** | **string** |  | 
**subscription_schedule** | **string** |  | 
**monthly_inboxes** | **int** |  | 
**monthly_receive** | **int** |  | 
**oauth_connections** | **int** |  | 
**storage_bytes** | **int** |  | 
**total_inboxes** | **int** |  | 
**phone_numbers** | **int** |  | 
**phone_provision_request_limit** | **int** |  | 
**monthly_send** | **int** |  | 
**domains** | **int** |  | 
**members** | **int** |  | 
**aliases** | **int** |  | 
**threads** | **int** |  | 
**recipients** | **int** |  | 
**attachments** | **boolean** |  | 
**bulk** | **boolean** |  | 
**permanent_inbox** | **boolean** |  | 
**contacts** | **boolean** |  | 
**webhooks** | **boolean** |  | 
**password** | **boolean** |  | 
**inbox_rulesets** | **boolean** |  | 
**zapier** | **boolean** |  | 
**tracking_pixels** | **boolean** |  | 
**inbox_forwarders** | **boolean** |  | 
**inbox_repliers** | **boolean** |  | 
**attachment_automations** | **boolean** |  | 
**created_at** | **DateTime** |  | 
**updated_at** | **DateTime** |  | 
**monthly_get_mail_server_records** | **int** |  | 
**monthly_verify_email_address** | **int** |  | 
**metered** | **boolean** |  | 
**max_unique_recipients** | **int** |  | 
**external_plan_id** | **string** |  | [optional] 
**external_validation_plan_id** | **string** | Use validation entity | [optional] 
**external_validation_subscription_item_id** | **string** | Use validation entity | [optional] 
**send_with_queue** | **boolean** |  | [optional] 
**trial_days** | **int** |  | [optional] 
**cancel_at** | **DateTime** |  | [optional] 
**trial_end** | **DateTime** |  | [optional] 
**trial_start** | **DateTime** |  | [optional] 
**trial_adjustment_reason** | **string** |  | [optional] 
**trial_adjusted_at** | **DateTime** |  | [optional] 
**saml_sso** | **boolean** |  | [optional] 
**oidc_sso** | **boolean** |  | [optional] 
**scim_provisioning** | **boolean** |  | [optional] 
**demo_days_remaining** | **int** |  | [optional] 
**organizations** | **int** |  | [optional] 
**email_feature_check** | **boolean** |  | [optional] 
**backup** | **boolean** |  | [optional] 
**screenshots** | **boolean** |  | [optional] 
**device_previews** | **boolean** |  | [optional] 
**user_permissions** | **boolean** |  | [optional] 
**environments** | **boolean** |  | [optional] 
**import_export** | **boolean** |  | [optional] 
**audit_logs** | **boolean** |  | [optional] 
**deliverability_test** | **boolean** |  | [optional] 
**email_audit** | **boolean** |  | [optional] 
**inbox_warm_up** | **boolean** |  | [optional] 
**warmup_premium_seed_access** | **boolean** |  | [optional] 
**domain_monitor** | **boolean** |  | [optional] 
**campaign_probe** | **boolean** |  | [optional] 
**virtual_totp_devices** | **boolean** |  | [optional] 
**current_period_end** | **DateTime** |  | 
**current_period_start** | **DateTime** |  | 
**subscription_status** | **string** |  | [optional] 
**subscription_status_is_bad** | **boolean** |  | 
**daily_receive** | **int** |  | 
**daily_send** | **int** |  | 
**max_email_size_mb** | **int** |  | 
**ai_transformers** | **boolean** |  | 
**gmail_inbox_connection** | **boolean** |  | 
**ai_destination_sheets** | **boolean** |  | 
**gmail_inbox_connection_limit** | **int** |  | 
**permits_external_send** | **boolean** |  | [optional] 
**total_permanent_inboxes** | **int** |  | [optional] 
**monthly_temporary_inboxes** | **int** |  | [optional] 
**agents** | **int** | Maximum active API or MCP agent connections. Null identifies a legacy unlimited subscription. | [optional] 
**max_inbox_placement_seed_addresses_per_test** | **int** | Maximum seed inbox addresses assigned to one inbox placement test. | 
**max_automated_inbox_placement_schedules** | **int** | Maximum non-deleted automated inbox placement schedules. Paused schedules count; deleted schedules release capacity. | 
**included_warmup_sender_seats** | **int** | Warmup sender seats included by the base subscription before paid add-ons. | 
**included_monthly_warmup_credits_per_sender** | **int** |  | 
**warmup_controlled_recipient_credit_weight** | **int** |  | 
**warmup_premium_recipient_credit_weight** | **int** |  | 
**load_test** | **boolean** |  | [optional] 
**cost_major** | **double** | Subscription cost in major currency units for analytics and conversion value reporting. | [optional] 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



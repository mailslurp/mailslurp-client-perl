# MailSlurp::Object::TrackedEmailDto

## Load the model package
```perl
use MailSlurp::Object::TrackedEmailDto;
```

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  | 
**batch_id** | **string** |  | 
**recipient** | **string** |  | 
**external_id** | **string** |  | [optional] 
**campaign** | **string** |  | [optional] 
**tags** | **ARRAY[string]** |  | 
**metadata** | **HASH[string,string]** |  | 
**inbox_id** | **string** |  | [optional] 
**track_opens** | **boolean** |  | 
**track_clicks** | **boolean** |  | 
**state** | **string** | Highest engagement reached by a tracked email | 
**open_count** | **int** |  | 
**human_open_count** | **int** |  | 
**click_count** | **int** |  | 
**first_open_at** | **DateTime** |  | [optional] 
**first_human_open_at** | **DateTime** |  | [optional] 
**last_open_at** | **DateTime** |  | [optional] 
**first_click_at** | **DateTime** |  | [optional] 
**replied_at** | **DateTime** |  | [optional] 
**stopped_at** | **DateTime** |  | [optional] 
**created_at** | **DateTime** |  | 

[[Back to Model list]](../README#documentation-for-models) [[Back to API list]](../README#documentation-for-api-endpoints) [[Back to README]](../README)



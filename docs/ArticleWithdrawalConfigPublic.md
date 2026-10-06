# ArticleWithdrawalConfigPublic


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**article_id** | **str** |  | 
**article_extension_id** | **str** |  | 
**country_code** | **str** |  | 
**status** | [**WithdrawalConfigStatus**](WithdrawalConfigStatus.md) |  | 
**effective_from** | **datetime** |  | 
**previous_config_id** | **str** |  | 
**withdrawal_period_days** | **int** |  | 
**withdrawal_policy** | [**WithdrawalPolicy**](WithdrawalPolicy.md) |  | 
**handling_mode** | [**WithdrawalHandlingMode**](WithdrawalHandlingMode.md) |  | 
**withdrawal_policy_document_id** | **str** |  | 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 

## Example

```python
from tiru_pay_service_api.models.article_withdrawal_config_public import ArticleWithdrawalConfigPublic

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleWithdrawalConfigPublic from a JSON string
article_withdrawal_config_public_instance = ArticleWithdrawalConfigPublic.from_json(json)
# print the JSON string representation of the object
print(ArticleWithdrawalConfigPublic.to_json())

# convert the object into a dict
article_withdrawal_config_public_dict = article_withdrawal_config_public_instance.to_dict()
# create an instance of ArticleWithdrawalConfigPublic from a dict
article_withdrawal_config_public_from_dict = ArticleWithdrawalConfigPublic.from_dict(article_withdrawal_config_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



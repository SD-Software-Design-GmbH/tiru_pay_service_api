# ArticleWithdrawalConfigCreate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**article_id** | **str** |  | [optional] 
**article_extension_id** | **str** |  | [optional] 
**country_code** | **str** |  | [optional] 
**effective_from** | **datetime** |  | [optional] 
**withdrawal_period_days** | **int** |  | [optional] 
**withdrawal_policy** | [**WithdrawalPolicy**](WithdrawalPolicy.md) |  | 
**handling_mode** | [**WithdrawalHandlingMode**](WithdrawalHandlingMode.md) |  | 
**withdrawal_policy_document_id** | **str** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.article_withdrawal_config_create import ArticleWithdrawalConfigCreate

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleWithdrawalConfigCreate from a JSON string
article_withdrawal_config_create_instance = ArticleWithdrawalConfigCreate.from_json(json)
# print the JSON string representation of the object
print(ArticleWithdrawalConfigCreate.to_json())

# convert the object into a dict
article_withdrawal_config_create_dict = article_withdrawal_config_create_instance.to_dict()
# create an instance of ArticleWithdrawalConfigCreate from a dict
article_withdrawal_config_create_from_dict = ArticleWithdrawalConfigCreate.from_dict(article_withdrawal_config_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



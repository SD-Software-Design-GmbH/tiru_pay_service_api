# ArticleWithdrawalConfigDraftUpdate

Update fields on a DRAFT config. Only allowed while status=DRAFT.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**effective_from** | **datetime** |  | [optional] 
**withdrawal_period_days** | **int** |  | [optional] 
**withdrawal_policy** | [**WithdrawalPolicy**](WithdrawalPolicy.md) |  | [optional] 
**handling_mode** | [**WithdrawalHandlingMode**](WithdrawalHandlingMode.md) |  | [optional] 
**withdrawal_policy_document_id** | **str** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.article_withdrawal_config_draft_update import ArticleWithdrawalConfigDraftUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleWithdrawalConfigDraftUpdate from a JSON string
article_withdrawal_config_draft_update_instance = ArticleWithdrawalConfigDraftUpdate.from_json(json)
# print the JSON string representation of the object
print(ArticleWithdrawalConfigDraftUpdate.to_json())

# convert the object into a dict
article_withdrawal_config_draft_update_dict = article_withdrawal_config_draft_update_instance.to_dict()
# create an instance of ArticleWithdrawalConfigDraftUpdate from a dict
article_withdrawal_config_draft_update_from_dict = ArticleWithdrawalConfigDraftUpdate.from_dict(article_withdrawal_config_draft_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



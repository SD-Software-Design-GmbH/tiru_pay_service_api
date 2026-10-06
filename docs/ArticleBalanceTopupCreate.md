# ArticleBalanceTopupCreate

Schema for creating an ArticleBalanceTopup.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**article_id** | **str** |  | [optional] 
**article_extension_id** | **str** |  | [optional] 
**balance_type_id** | **str** |  | 
**topup_amount** | [**TopupAmount**](TopupAmount.md) |  | 

## Example

```python
from tiru_pay_service_api.models.article_balance_topup_create import ArticleBalanceTopupCreate

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleBalanceTopupCreate from a JSON string
article_balance_topup_create_instance = ArticleBalanceTopupCreate.from_json(json)
# print the JSON string representation of the object
print(ArticleBalanceTopupCreate.to_json())

# convert the object into a dict
article_balance_topup_create_dict = article_balance_topup_create_instance.to_dict()
# create an instance of ArticleBalanceTopupCreate from a dict
article_balance_topup_create_from_dict = ArticleBalanceTopupCreate.from_dict(article_balance_topup_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



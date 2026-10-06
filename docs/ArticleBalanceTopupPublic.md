# ArticleBalanceTopupPublic

Schema for returning ArticleBalanceTopup information.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**article_id** | **str** |  | 
**article_extension_id** | **str** |  | 
**balance_type_id** | **str** |  | 
**topup_amount** | **str** |  | 

## Example

```python
from tiru_pay_service_api.models.article_balance_topup_public import ArticleBalanceTopupPublic

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleBalanceTopupPublic from a JSON string
article_balance_topup_public_instance = ArticleBalanceTopupPublic.from_json(json)
# print the JSON string representation of the object
print(ArticleBalanceTopupPublic.to_json())

# convert the object into a dict
article_balance_topup_public_dict = article_balance_topup_public_instance.to_dict()
# create an instance of ArticleBalanceTopupPublic from a dict
article_balance_topup_public_from_dict = ArticleBalanceTopupPublic.from_dict(article_balance_topup_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



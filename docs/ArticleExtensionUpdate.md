# ArticleExtensionUpdate

The ArticleExtensionUpdate schema which is used to update an existing article extension.  Sending any of net_price, gross_price, net_price_tiers or gross_price_tiers replaces the extension's whole price, including its net/gross mode.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**net_price** | [**NetPrice**](NetPrice.md) |  | [optional] 
**gross_price** | [**GrossPrice**](GrossPrice.md) |  | [optional] 
**net_price_tiers** | [**List[PriceTierInput]**](PriceTierInput.md) | Net price tiers by quantity. The first tier starts at 1, boundaries ascend strictly. | [optional] 
**gross_price_tiers** | [**List[PriceTierInput]**](PriceTierInput.md) | Gross (tax-included) price tiers by quantity. The first tier starts at 1, boundaries ascend strictly. | [optional] 
**price_tier_mode** | [**PriceTierMode**](PriceTierMode.md) | How tiers are billed: graduated (default) or volume. Ignored for a flat price. | [optional] 
**name** | **str** |  | [optional] 
**description** | **str** |  | [optional] 
**hidden** | **bool** |  | [optional] 
**allow_multiple** | **bool** |  | [optional] 
**features** | [**List[ArticleExtensionCreateFeaturesInner]**](ArticleExtensionCreateFeaturesInner.md) |  | [optional] 
**balance_topups** | [**List[ArticleBalanceTopupCreate]**](ArticleBalanceTopupCreate.md) |  | [optional] 
**name_translations** | **Dict[str, str]** |  | [optional] 
**description_translations** | **Dict[str, str]** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.article_extension_update import ArticleExtensionUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleExtensionUpdate from a JSON string
article_extension_update_instance = ArticleExtensionUpdate.from_json(json)
# print the JSON string representation of the object
print(ArticleExtensionUpdate.to_json())

# convert the object into a dict
article_extension_update_dict = article_extension_update_instance.to_dict()
# create an instance of ArticleExtensionUpdate from a dict
article_extension_update_from_dict = ArticleExtensionUpdate.from_dict(article_extension_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



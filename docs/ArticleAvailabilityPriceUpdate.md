# ArticleAvailabilityPriceUpdate

Schema for replacing an article availability's own price.  The price takes effect immediately for new orders. Leave every price field unset to drop the own price and inherit the article's/extension's price.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**net_price** | [**NetPrice**](NetPrice.md) |  | [optional] 
**gross_price** | [**GrossPrice**](GrossPrice.md) |  | [optional] 
**net_price_tiers** | [**List[PriceTierInput]**](PriceTierInput.md) | Net price tiers by quantity. The first tier starts at 1, boundaries ascend strictly. | [optional] 
**gross_price_tiers** | [**List[PriceTierInput]**](PriceTierInput.md) | Gross (tax-included) price tiers by quantity. The first tier starts at 1, boundaries ascend strictly. | [optional] 
**price_tier_mode** | [**PriceTierMode**](PriceTierMode.md) | How tiers are billed: graduated (default) or volume. Ignored for a flat price. | [optional] 

## Example

```python
from tiru_pay_service_api.models.article_availability_price_update import ArticleAvailabilityPriceUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleAvailabilityPriceUpdate from a JSON string
article_availability_price_update_instance = ArticleAvailabilityPriceUpdate.from_json(json)
# print the JSON string representation of the object
print(ArticleAvailabilityPriceUpdate.to_json())

# convert the object into a dict
article_availability_price_update_dict = article_availability_price_update_instance.to_dict()
# create an instance of ArticleAvailabilityPriceUpdate from a dict
article_availability_price_update_from_dict = ArticleAvailabilityPriceUpdate.from_dict(article_availability_price_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



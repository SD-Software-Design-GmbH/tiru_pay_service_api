# ArticleAvailabilityCreate

Schema for creating an article availability.  Leave every price field unset to inherit the article's/extension's price.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**net_price** | [**NetPrice**](NetPrice.md) |  | [optional] 
**gross_price** | [**GrossPrice**](GrossPrice.md) |  | [optional] 
**net_price_tiers** | [**List[PriceTierInput]**](PriceTierInput.md) | Net price tiers by quantity. The first tier starts at 1, boundaries ascend strictly. | [optional] 
**gross_price_tiers** | [**List[PriceTierInput]**](PriceTierInput.md) | Gross (tax-included) price tiers by quantity. The first tier starts at 1, boundaries ascend strictly. | [optional] 
**price_tier_mode** | [**PriceTierMode**](PriceTierMode.md) | How tiers are billed: graduated (default) or volume. Ignored for a flat price. | [optional] 
**article_id** | **str** |  | [optional] 
**article_extension_id** | **str** |  | [optional] 
**tax_category_id** | **str** |  | 
**currency** | **str** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.article_availability_create import ArticleAvailabilityCreate

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleAvailabilityCreate from a JSON string
article_availability_create_instance = ArticleAvailabilityCreate.from_json(json)
# print the JSON string representation of the object
print(ArticleAvailabilityCreate.to_json())

# convert the object into a dict
article_availability_create_dict = article_availability_create_instance.to_dict()
# create an instance of ArticleAvailabilityCreate from a dict
article_availability_create_from_dict = ArticleAvailabilityCreate.from_dict(article_availability_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



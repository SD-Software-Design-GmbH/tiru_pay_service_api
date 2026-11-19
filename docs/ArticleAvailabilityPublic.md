# ArticleAvailabilityPublic

Schema for returning an article availability, with net and gross prices always populated via live derivation, tier by tier.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**article_id** | **str** |  | 
**article_extension_id** | **str** |  | 
**tax_category_id** | **str** |  | 
**country_code** | **str** |  | 
**currency** | **str** |  | 
**net_price** | **str** | Net price of the first tier. | 
**gross_price** | **str** | Gross price of the first tier. | 
**net_price_tiers** | [**List[PriceTierOutput]**](PriceTierOutput.md) | Full net tier table in this country. | 
**gross_price_tiers** | [**List[PriceTierOutput]**](PriceTierOutput.md) | Full gross tier table in this country. | 
**price_tier_mode** | [**PriceTierMode**](PriceTierMode.md) | How the tiers are billed: graduated or volume. | 
**has_own_price** | **bool** |  | 
**country** | [**CountryPublic**](CountryPublic.md) |  | 

## Example

```python
from tiru_pay_service_api.models.article_availability_public import ArticleAvailabilityPublic

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleAvailabilityPublic from a JSON string
article_availability_public_instance = ArticleAvailabilityPublic.from_json(json)
# print the JSON string representation of the object
print(ArticleAvailabilityPublic.to_json())

# convert the object into a dict
article_availability_public_dict = article_availability_public_instance.to_dict()
# create an instance of ArticleAvailabilityPublic from a dict
article_availability_public_from_dict = ArticleAvailabilityPublic.from_dict(article_availability_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



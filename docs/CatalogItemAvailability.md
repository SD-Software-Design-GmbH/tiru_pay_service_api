# CatalogItemAvailability

Price and tax of a catalog item in one country.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**availability_id** | **str** |  | 
**country_code** | **str** |  | 
**tax_category_id** | **str** |  | 
**tax_rate** | **str** | Tax rate in percent | 
**net_price** | **str** |  | 
**gross_price** | **str** |  | 
**net_price_tiers** | [**List[PriceTierOutput]**](PriceTierOutput.md) | Full net tier table in this country | 
**gross_price_tiers** | [**List[PriceTierOutput]**](PriceTierOutput.md) | Full gross tier table in this country | 
**price_tier_mode** | [**PriceTierMode**](PriceTierMode.md) | How the tiers are billed: graduated or volume | 
**currency** | **str** | Currency of the price; the service currency applies when empty | [optional] 
**has_own_price** | **bool** | Whether the price is specific to this country | 

## Example

```python
from tiru_pay_service_api.models.catalog_item_availability import CatalogItemAvailability

# TODO update the JSON string below
json = "{}"
# create an instance of CatalogItemAvailability from a JSON string
catalog_item_availability_instance = CatalogItemAvailability.from_json(json)
# print the JSON string representation of the object
print(CatalogItemAvailability.to_json())

# convert the object into a dict
catalog_item_availability_dict = catalog_item_availability_instance.to_dict()
# create an instance of CatalogItemAvailability from a dict
catalog_item_availability_from_dict = CatalogItemAvailability.from_dict(catalog_item_availability_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



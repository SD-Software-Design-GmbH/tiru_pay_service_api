# CountryPriceDelta

The price an item has in one country before and after the group applies.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | [**PriceChangeImpactTargetKind**](PriceChangeImpactTargetKind.md) |  | 
**item_id** | **str** | Article, extension or PAYG plan. | 
**item_name** | **str** |  | 
**detail** | **str** | For a PAYG price: the usage category. | [optional] 
**has_own_price** | **bool** | True if the country has its own price; false if it follows the base price. | 
**currency** | **str** |  | 
**old_price** | [**PriceTable**](PriceTable.md) |  | 
**new_price** | [**PriceTable**](PriceTable.md) |  | 
**change_pct** | **str** | Change of the first tier&#39;s net price in percent, null if the old price is 0. | [optional] 

## Example

```python
from tiru_pay_service_api.models.country_price_delta import CountryPriceDelta

# TODO update the JSON string below
json = "{}"
# create an instance of CountryPriceDelta from a JSON string
country_price_delta_instance = CountryPriceDelta.from_json(json)
# print the JSON string representation of the object
print(CountryPriceDelta.to_json())

# convert the object into a dict
country_price_delta_dict = country_price_delta_instance.to_dict()
# create an instance of CountryPriceDelta from a dict
country_price_delta_from_dict = CountryPriceDelta.from_dict(country_price_delta_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



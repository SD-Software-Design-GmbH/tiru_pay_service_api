# OrderCountryUpdate

Schema for setting/replacing a draft order's tax-country override.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**country_code** | **str** |  | 
**update_currency** | **bool** |  | [optional] [default to False]

## Example

```python
from tiru_pay_service_api.models.order_country_update import OrderCountryUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of OrderCountryUpdate from a JSON string
order_country_update_instance = OrderCountryUpdate.from_json(json)
# print the JSON string representation of the object
print(OrderCountryUpdate.to_json())

# convert the object into a dict
order_country_update_dict = order_country_update_instance.to_dict()
# create an instance of OrderCountryUpdate from a dict
order_country_update_from_dict = OrderCountryUpdate.from_dict(order_country_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



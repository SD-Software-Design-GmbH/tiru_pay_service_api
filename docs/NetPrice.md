# NetPrice

Net price per unit. Shorthand for a single net tier starting at quantity 1.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------

## Example

```python
from tiru_pay_service_api.models.net_price import NetPrice

# TODO update the JSON string below
json = "{}"
# create an instance of NetPrice from a JSON string
net_price_instance = NetPrice.from_json(json)
# print the JSON string representation of the object
print(NetPrice.to_json())

# convert the object into a dict
net_price_dict = net_price_instance.to_dict()
# create an instance of NetPrice from a dict
net_price_from_dict = NetPrice.from_dict(net_price_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# ChangeSubscriptionExtension

One extension line in a subscription up/downgrade request.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**extension_id** | **str** |  | 
**quantity** | [**Quantity**](Quantity.md) |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.change_subscription_extension import ChangeSubscriptionExtension

# TODO update the JSON string below
json = "{}"
# create an instance of ChangeSubscriptionExtension from a JSON string
change_subscription_extension_instance = ChangeSubscriptionExtension.from_json(json)
# print the JSON string representation of the object
print(ChangeSubscriptionExtension.to_json())

# convert the object into a dict
change_subscription_extension_dict = change_subscription_extension_instance.to_dict()
# create an instance of ChangeSubscriptionExtension from a dict
change_subscription_extension_from_dict = ChangeSubscriptionExtension.from_dict(change_subscription_extension_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



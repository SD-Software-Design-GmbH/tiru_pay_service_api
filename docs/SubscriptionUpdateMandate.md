# SubscriptionUpdateMandate

Schema for switching the payment partner and method on a subscription.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**mandate_id** | **str** |  | 

## Example

```python
from tiru_pay_service_api.models.subscription_update_mandate import SubscriptionUpdateMandate

# TODO update the JSON string below
json = "{}"
# create an instance of SubscriptionUpdateMandate from a JSON string
subscription_update_mandate_instance = SubscriptionUpdateMandate.from_json(json)
# print the JSON string representation of the object
print(SubscriptionUpdateMandate.to_json())

# convert the object into a dict
subscription_update_mandate_dict = subscription_update_mandate_instance.to_dict()
# create an instance of SubscriptionUpdateMandate from a dict
subscription_update_mandate_from_dict = SubscriptionUpdateMandate.from_dict(subscription_update_mandate_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



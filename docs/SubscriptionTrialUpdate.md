# SubscriptionTrialUpdate

Schema for moving the end of a running Trial.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**trial_ends_at** | **datetime** | New end of the Trial with time zone, in the future. null lets the Trial run without end. | 

## Example

```python
from tiru_pay_service_api.models.subscription_trial_update import SubscriptionTrialUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of SubscriptionTrialUpdate from a JSON string
subscription_trial_update_instance = SubscriptionTrialUpdate.from_json(json)
# print the JSON string representation of the object
print(SubscriptionTrialUpdate.to_json())

# convert the object into a dict
subscription_trial_update_dict = subscription_trial_update_instance.to_dict()
# create an instance of SubscriptionTrialUpdate from a dict
subscription_trial_update_from_dict = SubscriptionTrialUpdate.from_dict(subscription_trial_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



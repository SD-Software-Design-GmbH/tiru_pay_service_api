# ChangeSubscriptionRequest

Request body for upgrading or downgrading a subscription.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**new_article_id** | **str** |  | 
**new_extensions** | [**List[ChangeSubscriptionExtension]**](ChangeSubscriptionExtension.md) |  | [optional] 
**coupon_code** | **str** | Code of a new recurring coupon to attach to the subscription. Applied immediately on an upgrade, deferred until the change lands on a downgrade. | [optional] 

## Example

```python
from tiru_pay_service_api.models.change_subscription_request import ChangeSubscriptionRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ChangeSubscriptionRequest from a JSON string
change_subscription_request_instance = ChangeSubscriptionRequest.from_json(json)
# print the JSON string representation of the object
print(ChangeSubscriptionRequest.to_json())

# convert the object into a dict
change_subscription_request_dict = change_subscription_request_instance.to_dict()
# create an instance of ChangeSubscriptionRequest from a dict
change_subscription_request_from_dict = ChangeSubscriptionRequest.from_dict(change_subscription_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



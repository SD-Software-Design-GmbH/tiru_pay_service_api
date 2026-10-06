# CancelSubscriptionInternalRequest

Request body for cancelling a subscription (admin/service).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**internal_cancellation_reason** | [**InternalCancellationReason**](InternalCancellationReason.md) | The internal reason for cancelling the subscription, which should be set by a service_user/admin if this cancellation is not initiated on the request of a customer | [optional] 
**user_cancellation_reason** | [**UserCancellationReason**](UserCancellationReason.md) | The user reason for cancelling the subscription, only set this as a service_user/admin if you are proxying a cancellation that was initiated by the customer | [optional] 

## Example

```python
from tiru_pay_service_api.models.cancel_subscription_internal_request import CancelSubscriptionInternalRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CancelSubscriptionInternalRequest from a JSON string
cancel_subscription_internal_request_instance = CancelSubscriptionInternalRequest.from_json(json)
# print the JSON string representation of the object
print(CancelSubscriptionInternalRequest.to_json())

# convert the object into a dict
cancel_subscription_internal_request_dict = cancel_subscription_internal_request_instance.to_dict()
# create an instance of CancelSubscriptionInternalRequest from a dict
cancel_subscription_internal_request_from_dict = CancelSubscriptionInternalRequest.from_dict(cancel_subscription_internal_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



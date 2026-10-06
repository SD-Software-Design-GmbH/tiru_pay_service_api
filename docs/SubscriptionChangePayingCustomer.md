# SubscriptionChangePayingCustomer

Schema for scheduling a new paying customer on a subscription.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**paying_customer_id** | **str** | Customer of the same service who pays from the next billing period on. The subscription&#39;s own customer means they pay for themselves again. | 
**mandate_id** | **str** | Valid or pending mandate of that customer to charge. | 

## Example

```python
from tiru_pay_service_api.models.subscription_change_paying_customer import SubscriptionChangePayingCustomer

# TODO update the JSON string below
json = "{}"
# create an instance of SubscriptionChangePayingCustomer from a JSON string
subscription_change_paying_customer_instance = SubscriptionChangePayingCustomer.from_json(json)
# print the JSON string representation of the object
print(SubscriptionChangePayingCustomer.to_json())

# convert the object into a dict
subscription_change_paying_customer_dict = subscription_change_paying_customer_instance.to_dict()
# create an instance of SubscriptionChangePayingCustomer from a dict
subscription_change_paying_customer_from_dict = SubscriptionChangePayingCustomer.from_dict(subscription_change_paying_customer_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



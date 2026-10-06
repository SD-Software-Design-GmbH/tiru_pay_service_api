# SubscriptionPayingCustomerChangePublic

A scheduled paying customer change and the next renewal amount it results in.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**subscription_id** | **str** |  | 
**new_paying_customer_id** | **str** |  | 
**new_mandate_id** | **str** |  | 
**effective_at** | **datetime** | Start of the billing period the new paying customer pays for. | 
**next_gross_amount** | **str** | Gross amount of the next renewal, taxed for the new payer. | 
**currency_code** | **str** |  | 

## Example

```python
from tiru_pay_service_api.models.subscription_paying_customer_change_public import SubscriptionPayingCustomerChangePublic

# TODO update the JSON string below
json = "{}"
# create an instance of SubscriptionPayingCustomerChangePublic from a JSON string
subscription_paying_customer_change_public_instance = SubscriptionPayingCustomerChangePublic.from_json(json)
# print the JSON string representation of the object
print(SubscriptionPayingCustomerChangePublic.to_json())

# convert the object into a dict
subscription_paying_customer_change_public_dict = subscription_paying_customer_change_public_instance.to_dict()
# create an instance of SubscriptionPayingCustomerChangePublic from a dict
subscription_paying_customer_change_public_from_dict = SubscriptionPayingCustomerChangePublic.from_dict(subscription_paying_customer_change_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



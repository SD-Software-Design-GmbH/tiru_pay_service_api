# OrderSetPayingCustomer

Schema for setting who pays a draft order.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**paying_customer_id** | **str** | Customer of the same service who pays this order. Null or the order&#39;s own customer means the customer pays for themselves. | [optional] 

## Example

```python
from tiru_pay_service_api.models.order_set_paying_customer import OrderSetPayingCustomer

# TODO update the JSON string below
json = "{}"
# create an instance of OrderSetPayingCustomer from a JSON string
order_set_paying_customer_instance = OrderSetPayingCustomer.from_json(json)
# print the JSON string representation of the object
print(OrderSetPayingCustomer.to_json())

# convert the object into a dict
order_set_paying_customer_dict = order_set_paying_customer_instance.to_dict()
# create an instance of OrderSetPayingCustomer from a dict
order_set_paying_customer_from_dict = OrderSetPayingCustomer.from_dict(order_set_paying_customer_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# OrderLinkCustomer

Schema for linking a customer to a draft order that has none.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**customer_id** | **str** |  | 

## Example

```python
from tiru_pay_service_api.models.order_link_customer import OrderLinkCustomer

# TODO update the JSON string below
json = "{}"
# create an instance of OrderLinkCustomer from a JSON string
order_link_customer_instance = OrderLinkCustomer.from_json(json)
# print the JSON string representation of the object
print(OrderLinkCustomer.to_json())

# convert the object into a dict
order_link_customer_dict = order_link_customer_instance.to_dict()
# create an instance of OrderLinkCustomer from a dict
order_link_customer_from_dict = OrderLinkCustomer.from_dict(order_link_customer_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# OrderCreate

Schema for creating an Order.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**order_number** | **str** |  | [optional] 
**service_id** | **str** |  | 
**customer_id** | **str** |  | [optional] 
**paying_customer_id** | **str** | Customer of the same service who pays this order, if someone other than the customer pays. The customer gets the features; the paying customer pays, gets the invoice and completes the checkout. | [optional] 
**country_code** | **str** |  | [optional] 
**items** | [**List[OrderPositionCreate]**](OrderPositionCreate.md) |  | [optional] 
**valid_till** | **datetime** |  | [optional] 
**start_trial** | **bool** | Start a Trial of the order&#39;s subscription article instead of buying it right away. The article must offer a Trial and the customer must be eligible. | [optional] [default to False]
**trial_duration_value** | **int** | Trial length for this order, overriding the article&#39;s. Only with start_trial. | [optional] 
**trial_duration_unit** | [**Interval**](Interval.md) | Unit of trial_duration_value. Only with start_trial. | [optional] 

## Example

```python
from tiru_pay_service_api.models.order_create import OrderCreate

# TODO update the JSON string below
json = "{}"
# create an instance of OrderCreate from a JSON string
order_create_instance = OrderCreate.from_json(json)
# print the JSON string representation of the object
print(OrderCreate.to_json())

# convert the object into a dict
order_create_dict = order_create_instance.to_dict()
# create an instance of OrderCreate from a dict
order_create_from_dict = OrderCreate.from_dict(order_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



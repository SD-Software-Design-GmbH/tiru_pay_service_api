# OrderPositionCreate

Schema for creating an OrderPosition.  If unit_price is not provided, it will be automatically fetched from the article's net_price or article_extension's net_price.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**article_id** | **str** |  | [optional] 
**article_extension_id** | **str** |  | [optional] 
**balance_usage_id** | **str** |  | [optional] 
**tax_category_id** | **str** |  | [optional] 
**quantity** | [**Quantity**](Quantity.md) |  | [optional] 
**unit_price** | [**UnitPrice**](UnitPrice.md) |  | [optional] 
**unit_price_after_trial** | [**UnitPriceAfterTrial**](UnitPriceAfterTrial.md) |  | [optional] 
**sort_order** | **int** |  | [optional] [default to 0]
**overwrite_name** | **str** |  | [optional] 
**overwrite_description** | **str** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.order_position_create import OrderPositionCreate

# TODO update the JSON string below
json = "{}"
# create an instance of OrderPositionCreate from a JSON string
order_position_create_instance = OrderPositionCreate.from_json(json)
# print the JSON string representation of the object
print(OrderPositionCreate.to_json())

# convert the object into a dict
order_position_create_dict = order_position_create_instance.to_dict()
# create an instance of OrderPositionCreate from a dict
order_position_create_from_dict = OrderPositionCreate.from_dict(order_position_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



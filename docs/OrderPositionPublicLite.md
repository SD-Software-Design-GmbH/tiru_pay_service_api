# OrderPositionPublicLite

Schema for returning a lightweight representation of an OrderPosition.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**order_id** | **str** |  | 
**position_type** | [**OrderPositionType**](OrderPositionType.md) |  | 
**article_id** | **str** |  | 
**article_extension_id** | **str** |  | 
**balance_usage_id** | **str** |  | 
**tax_category_id** | **str** |  | 
**quantity** | **str** |  | 
**unit_price** | **str** |  | 
**total_price** | **str** |  | 
**discount_amount** | **str** |  | 
**total_price_after_discount** | **str** |  | 
**tax_rate** | **str** | Tax rate percentage applicable to this position. | [optional] 
**gross_price_after_discount** | **str** | total_price_after_discount converted to gross (tax-included) using tax_rate. None whenever tax_rate is None. | [optional] 
**article** | [**ArticlePublicLite**](ArticlePublicLite.md) |  | [optional] 
**article_extension** | [**ArticleExtensionPublicLite**](ArticleExtensionPublicLite.md) |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.order_position_public_lite import OrderPositionPublicLite

# TODO update the JSON string below
json = "{}"
# create an instance of OrderPositionPublicLite from a JSON string
order_position_public_lite_instance = OrderPositionPublicLite.from_json(json)
# print the JSON string representation of the object
print(OrderPositionPublicLite.to_json())

# convert the object into a dict
order_position_public_lite_dict = order_position_public_lite_instance.to_dict()
# create an instance of OrderPositionPublicLite from a dict
order_position_public_lite_from_dict = OrderPositionPublicLite.from_dict(order_position_public_lite_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



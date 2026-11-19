# OrderPositionPublic

Schema for returning a full representation of an OrderPosition.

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
**price_tier_from** | **int** | from_quantity of the price tier this position bills; null for a flat or manually priced position. | [optional] 
**price_tier_group_id** | **str** | Shared by the positions created from one tiered position request; null otherwise. | [optional] 
**unit_price_after_trial** | **str** | Trial orders only: net unit price per period once the Trial continues as a paid plan. None charges the catalog price. | [optional] 
**tax_rate** | **str** | Tax rate percentage applicable to this position. | [optional] 
**gross_price_after_discount** | **str** | total_price_after_discount converted to gross (tax-included) using tax_rate. None whenever tax_rate is None. | [optional] 
**regular_total_price** | **str** | Trial orders only: net price of the position per period once the Trial continues as a paid plan: unit_price_after_trial, else today&#39;s catalog price. The position itself costs nothing. None for other orders. | [optional] 
**regular_discount_amount** | **str** | Trial orders only: net discount of the order&#39;s coupon on regular_total_price, for the first paid period after the Trial. 0 if the coupon is no longer valid at the end of the Trial. | [optional] 
**article** | [**ArticlePublic**](ArticlePublic.md) |  | [optional] 
**article_extension** | [**ArticleExtensionPublic**](ArticleExtensionPublic.md) |  | [optional] 
**sort_order** | **int** |  | 
**overwrite_name** | **str** |  | 
**overwrite_description** | **str** |  | 

## Example

```python
from tiru_pay_service_api.models.order_position_public import OrderPositionPublic

# TODO update the JSON string below
json = "{}"
# create an instance of OrderPositionPublic from a JSON string
order_position_public_instance = OrderPositionPublic.from_json(json)
# print the JSON string representation of the object
print(OrderPositionPublic.to_json())

# convert the object into a dict
order_position_public_dict = order_position_public_instance.to_dict()
# create an instance of OrderPositionPublic from a dict
order_position_public_from_dict = OrderPositionPublic.from_dict(order_position_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



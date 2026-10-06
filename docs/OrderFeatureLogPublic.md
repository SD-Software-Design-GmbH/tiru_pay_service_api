# OrderFeatureLogPublic

Schema for returning a representation of an OrderFeatureGrant.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**order_id** | **str** |  | 
**customer_id** | **str** |  | 
**feature_id** | **str** |  | 
**quantity** | **int** |  | 
**granted_at** | **datetime** |  | 
**ended_at** | **datetime** |  | 
**subscription_id** | **str** |  | [optional] 
**feature** | [**FeaturePublic**](FeaturePublic.md) |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.order_feature_log_public import OrderFeatureLogPublic

# TODO update the JSON string below
json = "{}"
# create an instance of OrderFeatureLogPublic from a JSON string
order_feature_log_public_instance = OrderFeatureLogPublic.from_json(json)
# print the JSON string representation of the object
print(OrderFeatureLogPublic.to_json())

# convert the object into a dict
order_feature_log_public_dict = order_feature_log_public_instance.to_dict()
# create an instance of OrderFeatureLogPublic from a dict
order_feature_log_public_from_dict = OrderFeatureLogPublic.from_dict(order_feature_log_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



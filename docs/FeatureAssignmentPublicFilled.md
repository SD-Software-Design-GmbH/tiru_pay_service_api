# FeatureAssignmentPublicFilled

Schema which extends FeatureAssignmentPublic with the feature details

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**customer_id** | **str** |  | 
**feature_id** | **str** |  | 
**quantity** | **int** |  | 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 
**feature** | [**FeaturePublic**](FeaturePublic.md) |  | 

## Example

```python
from tiru_pay_service_api.models.feature_assignment_public_filled import FeatureAssignmentPublicFilled

# TODO update the JSON string below
json = "{}"
# create an instance of FeatureAssignmentPublicFilled from a JSON string
feature_assignment_public_filled_instance = FeatureAssignmentPublicFilled.from_json(json)
# print the JSON string representation of the object
print(FeatureAssignmentPublicFilled.to_json())

# convert the object into a dict
feature_assignment_public_filled_dict = feature_assignment_public_filled_instance.to_dict()
# create an instance of FeatureAssignmentPublicFilled from a dict
feature_assignment_public_filled_from_dict = FeatureAssignmentPublicFilled.from_dict(feature_assignment_public_filled_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



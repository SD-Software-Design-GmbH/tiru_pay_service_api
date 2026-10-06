# IntFeatBase

The IntFeatBase schema which is used to input an integer feature.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**feature_id** | **str** |  | 
**kind** | **str** |  | 
**value** | **int** |  | 

## Example

```python
from tiru_pay_service_api.models.int_feat_base import IntFeatBase

# TODO update the JSON string below
json = "{}"
# create an instance of IntFeatBase from a JSON string
int_feat_base_instance = IntFeatBase.from_json(json)
# print the JSON string representation of the object
print(IntFeatBase.to_json())

# convert the object into a dict
int_feat_base_dict = int_feat_base_instance.to_dict()
# create an instance of IntFeatBase from a dict
int_feat_base_from_dict = IntFeatBase.from_dict(int_feat_base_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



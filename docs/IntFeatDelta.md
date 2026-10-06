# IntFeatDelta

The IntFeatDelta schema which is used to input an integer feature delta. (use for extensions)

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**feature_id** | **str** |  | 
**kind** | **str** |  | 
**value** | **int** |  | 

## Example

```python
from tiru_pay_service_api.models.int_feat_delta import IntFeatDelta

# TODO update the JSON string below
json = "{}"
# create an instance of IntFeatDelta from a JSON string
int_feat_delta_instance = IntFeatDelta.from_json(json)
# print the JSON string representation of the object
print(IntFeatDelta.to_json())

# convert the object into a dict
int_feat_delta_dict = int_feat_delta_instance.to_dict()
# create an instance of IntFeatDelta from a dict
int_feat_delta_from_dict = IntFeatDelta.from_dict(int_feat_delta_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



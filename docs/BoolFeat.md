# BoolFeat

The BoolFeat schema which is used to input a boolean feature.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**feature_id** | **str** |  | 
**kind** | **str** |  | 
**value** | **bool** |  | 

## Example

```python
from tiru_pay_service_api.models.bool_feat import BoolFeat

# TODO update the JSON string below
json = "{}"
# create an instance of BoolFeat from a JSON string
bool_feat_instance = BoolFeat.from_json(json)
# print the JSON string representation of the object
print(BoolFeat.to_json())

# convert the object into a dict
bool_feat_dict = bool_feat_instance.to_dict()
# create an instance of BoolFeat from a dict
bool_feat_from_dict = BoolFeat.from_dict(bool_feat_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



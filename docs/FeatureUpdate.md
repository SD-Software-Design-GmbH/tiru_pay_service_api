# FeatureUpdate

FeatureUpdate schema which is used to update an existing feature.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**public_name** | **str** |  | [optional] 
**internal_name** | **str** |  | [optional] 
**description** | **str** |  | [optional] 
**type** | [**FeatureType**](FeatureType.md) |  | [optional] 
**public_name_translations** | **Dict[str, str]** |  | [optional] 
**description_translations** | **Dict[str, str]** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.feature_update import FeatureUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of FeatureUpdate from a JSON string
feature_update_instance = FeatureUpdate.from_json(json)
# print the JSON string representation of the object
print(FeatureUpdate.to_json())

# convert the object into a dict
feature_update_dict = feature_update_instance.to_dict()
# create an instance of FeatureUpdate from a dict
feature_update_from_dict = FeatureUpdate.from_dict(feature_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



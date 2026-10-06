# FeatureCreate

FeatureCreate schema which is used to create a new feature.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**public_name** | **str** | Public name of the feature | 
**internal_name** | **str** | Internal name of the feature, can be used to request the feature | 
**description** | **str** | Description of the feature | [optional] 
**type** | [**FeatureType**](FeatureType.md) | If this feature is a boolean or integer feature | [optional] 
**public_name_translations** | **Dict[str, str]** |  | [optional] 
**description_translations** | **Dict[str, str]** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.feature_create import FeatureCreate

# TODO update the JSON string below
json = "{}"
# create an instance of FeatureCreate from a JSON string
feature_create_instance = FeatureCreate.from_json(json)
# print the JSON string representation of the object
print(FeatureCreate.to_json())

# convert the object into a dict
feature_create_dict = feature_create_instance.to_dict()
# create an instance of FeatureCreate from a dict
feature_create_from_dict = FeatureCreate.from_dict(feature_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



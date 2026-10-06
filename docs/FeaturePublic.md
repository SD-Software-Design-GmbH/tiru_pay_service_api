# FeaturePublic

FeaturePublic schema which is used to return a feature to the client.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**public_name** | **str** | Public name of the feature | 
**internal_name** | **str** | Internal name of the feature, can be used to request the feature | 
**description** | **str** | Description of the feature | [optional] 
**type** | [**FeatureType**](FeatureType.md) | If this feature is a boolean or integer feature | [optional] 
**id** | **str** |  | 
**service_id** | **str** |  | 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 
**public_name_translations** | **Dict[str, str]** |  | [optional] 
**description_translations** | **Dict[str, str]** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.feature_public import FeaturePublic

# TODO update the JSON string below
json = "{}"
# create an instance of FeaturePublic from a JSON string
feature_public_instance = FeaturePublic.from_json(json)
# print the JSON string representation of the object
print(FeaturePublic.to_json())

# convert the object into a dict
feature_public_dict = feature_public_instance.to_dict()
# create an instance of FeaturePublic from a dict
feature_public_from_dict = FeaturePublic.from_dict(feature_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



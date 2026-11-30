# FeaturePublicLite

The FeaturePublicLite schema which is returned to the client.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**public_name** | **str** |  | 
**internal_name** | **str** | Internal name of the feature, can be used to request the feature | 
**type** | [**FeatureType**](FeatureType.md) |  | 

## Example

```python
from tiru_pay_service_api.models.feature_public_lite import FeaturePublicLite

# TODO update the JSON string below
json = "{}"
# create an instance of FeaturePublicLite from a JSON string
feature_public_lite_instance = FeaturePublicLite.from_json(json)
# print the JSON string representation of the object
print(FeaturePublicLite.to_json())

# convert the object into a dict
feature_public_lite_dict = feature_public_lite_instance.to_dict()
# create an instance of FeaturePublicLite from a dict
feature_public_lite_from_dict = FeaturePublicLite.from_dict(feature_public_lite_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



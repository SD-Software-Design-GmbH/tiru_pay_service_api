# ArticleExtensionFeatureLinkPublic

The ArticleExtensionFeatureLinkPublic schema which is returned to the client.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**feature_id** | **str** |  | 
**feature** | [**FeaturePublicLite**](FeaturePublicLite.md) |  | 
**value_bool** | **bool** |  | [optional] 
**value_int_delta** | **int** |  | [optional] 
**value** | [**Value1**](Value1.md) |  | 

## Example

```python
from tiru_pay_service_api.models.article_extension_feature_link_public import ArticleExtensionFeatureLinkPublic

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleExtensionFeatureLinkPublic from a JSON string
article_extension_feature_link_public_instance = ArticleExtensionFeatureLinkPublic.from_json(json)
# print the JSON string representation of the object
print(ArticleExtensionFeatureLinkPublic.to_json())

# convert the object into a dict
article_extension_feature_link_public_dict = article_extension_feature_link_public_instance.to_dict()
# create an instance of ArticleExtensionFeatureLinkPublic from a dict
article_extension_feature_link_public_from_dict = ArticleExtensionFeatureLinkPublic.from_dict(article_extension_feature_link_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



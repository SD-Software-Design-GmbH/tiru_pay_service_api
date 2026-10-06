# ArticleCategoryCreateFeaturesInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**feature_id** | **str** |  | 
**kind** | **str** |  | 
**value** | **int** |  | 

## Example

```python
from tiru_pay_service_api.models.article_category_create_features_inner import ArticleCategoryCreateFeaturesInner

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleCategoryCreateFeaturesInner from a JSON string
article_category_create_features_inner_instance = ArticleCategoryCreateFeaturesInner.from_json(json)
# print the JSON string representation of the object
print(ArticleCategoryCreateFeaturesInner.to_json())

# convert the object into a dict
article_category_create_features_inner_dict = article_category_create_features_inner_instance.to_dict()
# create an instance of ArticleCategoryCreateFeaturesInner from a dict
article_category_create_features_inner_from_dict = ArticleCategoryCreateFeaturesInner.from_dict(article_category_create_features_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



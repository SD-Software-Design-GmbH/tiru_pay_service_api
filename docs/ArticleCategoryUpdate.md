# ArticleCategoryUpdate

The ArticleCategoryUpdate schema which is used to update an existing article category.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**description** | **str** |  | [optional] 
**excluded_from_referral_spend** | **bool** |  | [optional] 
**unique_subscription** | **bool** |  | [optional] 
**trial_once** | **bool** |  | [optional] 
**features** | [**List[ArticleCategoryCreateFeaturesInner]**](ArticleCategoryCreateFeaturesInner.md) |  | [optional] 
**name_translations** | **Dict[str, str]** |  | [optional] 
**description_translations** | **Dict[str, str]** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.article_category_update import ArticleCategoryUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleCategoryUpdate from a JSON string
article_category_update_instance = ArticleCategoryUpdate.from_json(json)
# print the JSON string representation of the object
print(ArticleCategoryUpdate.to_json())

# convert the object into a dict
article_category_update_dict = article_category_update_instance.to_dict()
# create an instance of ArticleCategoryUpdate from a dict
article_category_update_from_dict = ArticleCategoryUpdate.from_dict(article_category_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



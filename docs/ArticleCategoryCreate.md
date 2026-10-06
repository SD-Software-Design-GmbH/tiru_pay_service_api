# ArticleCategoryCreate

The ArticleCategoryCreate schema which is used to create a new article category.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**description** | **str** |  | [optional] 
**excluded_from_referral_spend** | **bool** | If true, orders for articles (and their extensions) in this category never count toward a customer&#39;s cumulative spend for the referral program. | [optional] [default to False]
**service_id** | **str** |  | 
**features** | [**List[ArticleCategoryCreateFeaturesInner]**](ArticleCategoryCreateFeaturesInner.md) |  | [optional] 
**name_translations** | **Dict[str, str]** |  | [optional] 
**description_translations** | **Dict[str, str]** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.article_category_create import ArticleCategoryCreate

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleCategoryCreate from a JSON string
article_category_create_instance = ArticleCategoryCreate.from_json(json)
# print the JSON string representation of the object
print(ArticleCategoryCreate.to_json())

# convert the object into a dict
article_category_create_dict = article_category_create_instance.to_dict()
# create an instance of ArticleCategoryCreate from a dict
article_category_create_from_dict = ArticleCategoryCreate.from_dict(article_category_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



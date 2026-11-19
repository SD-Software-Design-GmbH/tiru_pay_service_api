# ArticleCategoryPublic

The ArticleCategoryPublic schema which is returned to the client.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**name** | **str** |  | 
**description** | **str** |  | [optional] 
**excluded_from_referral_spend** | **bool** |  | [optional] [default to False]
**unique_subscription** | **bool** |  | [optional] [default to False]
**trial_once** | **bool** |  | [optional] [default to False]
**feature_links** | [**List[ArticleCategoryFeatureLinkPublic]**](ArticleCategoryFeatureLinkPublic.md) |  | [optional] 
**service_id** | **str** |  | 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 
**name_translations** | **Dict[str, str]** |  | [optional] 
**description_translations** | **Dict[str, str]** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.article_category_public import ArticleCategoryPublic

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleCategoryPublic from a JSON string
article_category_public_instance = ArticleCategoryPublic.from_json(json)
# print the JSON string representation of the object
print(ArticleCategoryPublic.to_json())

# convert the object into a dict
article_category_public_dict = article_category_public_instance.to_dict()
# create an instance of ArticleCategoryPublic from a dict
article_category_public_from_dict = ArticleCategoryPublic.from_dict(article_category_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



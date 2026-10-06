# ArticleCategory

An article category is a category for articles.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**deleted_at** | **datetime** |  | [optional] 
**deleted_by** | **str** |  | [optional] 
**name** | **str** |  | 
**description** | **str** |  | [optional] 
**excluded_from_referral_spend** | **bool** | If true, orders for articles (and their extensions) in this category never count toward a customer&#39;s cumulative spend for the referral program. | [optional] [default to False]
**service_id** | **str** |  | 
**name_translations** | **Dict[str, str]** |  | [optional] 
**description_translations** | **Dict[str, str]** |  | [optional] 
**id** | **str** |  | [optional] 
**updated_at** | **datetime** |  | [optional] 
**created_at** | **datetime** |  | [optional] 
**import_external_id** | **str** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.article_category import ArticleCategory

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleCategory from a JSON string
article_category_instance = ArticleCategory.from_json(json)
# print the JSON string representation of the object
print(ArticleCategory.to_json())

# convert the object into a dict
article_category_dict = article_category_instance.to_dict()
# create an instance of ArticleCategory from a dict
article_category_from_dict = ArticleCategory.from_dict(article_category_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



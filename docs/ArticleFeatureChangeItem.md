# ArticleFeatureChangeItem

One feature's target value within a feature-set change payload.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**feature_id** | **str** |  | 
**value_bool** | **bool** |  | [optional] 
**value_int** | **int** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.article_feature_change_item import ArticleFeatureChangeItem

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleFeatureChangeItem from a JSON string
article_feature_change_item_instance = ArticleFeatureChangeItem.from_json(json)
# print the JSON string representation of the object
print(ArticleFeatureChangeItem.to_json())

# convert the object into a dict
article_feature_change_item_dict = article_feature_change_item_instance.to_dict()
# create an instance of ArticleFeatureChangeItem from a dict
article_feature_change_item_from_dict = ArticleFeatureChangeItem.from_dict(article_feature_change_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



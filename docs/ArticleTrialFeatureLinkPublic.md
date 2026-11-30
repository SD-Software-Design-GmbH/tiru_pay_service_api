# ArticleTrialFeatureLinkPublic

A feature value during a Trial, as returned to the client.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**feature_id** | **str** |  | 
**feature** | [**FeaturePublicLite**](FeaturePublicLite.md) |  | 
**value_bool** | **bool** |  | [optional] 
**value_int** | **int** |  | [optional] 
**value** | [**Value1**](Value1.md) |  | 

## Example

```python
from tiru_pay_service_api.models.article_trial_feature_link_public import ArticleTrialFeatureLinkPublic

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleTrialFeatureLinkPublic from a JSON string
article_trial_feature_link_public_instance = ArticleTrialFeatureLinkPublic.from_json(json)
# print the JSON string representation of the object
print(ArticleTrialFeatureLinkPublic.to_json())

# convert the object into a dict
article_trial_feature_link_public_dict = article_trial_feature_link_public_instance.to_dict()
# create an instance of ArticleTrialFeatureLinkPublic from a dict
article_trial_feature_link_public_from_dict = ArticleTrialFeatureLinkPublic.from_dict(article_trial_feature_link_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



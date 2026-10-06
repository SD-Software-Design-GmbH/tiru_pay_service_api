# ArticleChangeConsentPublic

Public representation of an article change consent.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**article_change_group_id** | **str** |  | 
**customer_id** | **str** |  | 
**status** | [**ArticleChangeConsentStatus**](ArticleChangeConsentStatus.md) |  | 
**responded_at** | **datetime** |  | [optional] 
**consented_by_user_id** | **str** |  | [optional] 
**testmode** | **bool** |  | 
**group** | [**ArticleChangeGroupPublic**](ArticleChangeGroupPublic.md) |  | 

## Example

```python
from tiru_pay_service_api.models.article_change_consent_public import ArticleChangeConsentPublic

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleChangeConsentPublic from a JSON string
article_change_consent_public_instance = ArticleChangeConsentPublic.from_json(json)
# print the JSON string representation of the object
print(ArticleChangeConsentPublic.to_json())

# convert the object into a dict
article_change_consent_public_dict = article_change_consent_public_instance.to_dict()
# create an instance of ArticleChangeConsentPublic from a dict
article_change_consent_public_from_dict = ArticleChangeConsentPublic.from_dict(article_change_consent_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



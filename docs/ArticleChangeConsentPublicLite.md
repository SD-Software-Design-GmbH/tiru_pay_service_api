# ArticleChangeConsentPublicLite

Lite article change consent schema.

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

## Example

```python
from tiru_pay_service_api.models.article_change_consent_public_lite import ArticleChangeConsentPublicLite

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleChangeConsentPublicLite from a JSON string
article_change_consent_public_lite_instance = ArticleChangeConsentPublicLite.from_json(json)
# print the JSON string representation of the object
print(ArticleChangeConsentPublicLite.to_json())

# convert the object into a dict
article_change_consent_public_lite_dict = article_change_consent_public_lite_instance.to_dict()
# create an instance of ArticleChangeConsentPublicLite from a dict
article_change_consent_public_lite_from_dict = ArticleChangeConsentPublicLite.from_dict(article_change_consent_public_lite_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



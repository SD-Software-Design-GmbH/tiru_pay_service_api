# ArticleChangeConsentSubmit

Schema for submitting a consent response.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**article_change_group_id** | **str** |  | 
**accepted** | **bool** |  | 

## Example

```python
from tiru_pay_service_api.models.article_change_consent_submit import ArticleChangeConsentSubmit

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleChangeConsentSubmit from a JSON string
article_change_consent_submit_instance = ArticleChangeConsentSubmit.from_json(json)
# print the JSON string representation of the object
print(ArticleChangeConsentSubmit.to_json())

# convert the object into a dict
article_change_consent_submit_dict = article_change_consent_submit_instance.to_dict()
# create an instance of ArticleChangeConsentSubmit from a dict
article_change_consent_submit_from_dict = ArticleChangeConsentSubmit.from_dict(article_change_consent_submit_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# PendingArticleChangePublic

Public representation of a pending article change for a customer.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**consent** | [**ArticleChangeConsentPublicLite**](ArticleChangeConsentPublicLite.md) |  | 
**group** | [**ArticleChangeGroupPublicLite**](ArticleChangeGroupPublicLite.md) |  | 
**changes** | [**List[ScheduledArticleChangePublic]**](ScheduledArticleChangePublic.md) |  | [optional] 
**affected_subscriptions** | [**List[SubscriptionPublic]**](SubscriptionPublic.md) |  | [optional] 
**termination_right** | [**TerminationRightInfo**](TerminationRightInfo.md) |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.pending_article_change_public import PendingArticleChangePublic

# TODO update the JSON string below
json = "{}"
# create an instance of PendingArticleChangePublic from a JSON string
pending_article_change_public_instance = PendingArticleChangePublic.from_json(json)
# print the JSON string representation of the object
print(PendingArticleChangePublic.to_json())

# convert the object into a dict
pending_article_change_public_dict = pending_article_change_public_instance.to_dict()
# create an instance of PendingArticleChangePublic from a dict
pending_article_change_public_from_dict = PendingArticleChangePublic.from_dict(pending_article_change_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



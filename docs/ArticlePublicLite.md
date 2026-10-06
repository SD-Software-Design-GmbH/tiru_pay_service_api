# ArticlePublicLite

The ArticlePublicLite schema which is returned to the client.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**name** | **str** |  | 
**description** | **str** |  | [optional] 
**net_price** | **str** |  | [optional] 
**gross_price** | **str** |  | [optional] 
**is_subscription** | **bool** |  | 
**allow_multiple** | **bool** |  | 
**interval** | [**Interval**](Interval.md) |  | [optional] 
**min_term_periods** | **int** |  | [optional] 
**article_category_id** | **str** |  | 
**feature_links** | [**List[ArticleFeatureLinkPublic]**](ArticleFeatureLinkPublic.md) | list of features with their values | [optional] 
**balance_topup_links** | [**List[ArticleBalanceTopupPublic]**](ArticleBalanceTopupPublic.md) | list of balance topups this article provides | [optional] 
**payg_activation_links** | [**List[ArticlePaygActivationPublic]**](ArticlePaygActivationPublic.md) | list of PAYG activations this article triggers | [optional] 
**document_links** | [**List[ArticleDocumentLinkPublicExtended]**](ArticleDocumentLinkPublicExtended.md) | list of documents this article unlocks | [optional] 

## Example

```python
from tiru_pay_service_api.models.article_public_lite import ArticlePublicLite

# TODO update the JSON string below
json = "{}"
# create an instance of ArticlePublicLite from a JSON string
article_public_lite_instance = ArticlePublicLite.from_json(json)
# print the JSON string representation of the object
print(ArticlePublicLite.to_json())

# convert the object into a dict
article_public_lite_dict = article_public_lite_instance.to_dict()
# create an instance of ArticlePublicLite from a dict
article_public_lite_from_dict = ArticlePublicLite.from_dict(article_public_lite_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# ArticleExtensionPublicLite

The ArticleExtensionPublicLite schema which is returned to the client.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**name** | **str** |  | 
**description** | **str** |  | [optional] 
**net_price** | **str** | Net price of the first tier, if priced net. | [optional] 
**gross_price** | **str** | Gross price of the first tier, if priced gross. | [optional] 
**net_price_tiers** | [**List[PriceTierOutput]**](PriceTierOutput.md) | Full net tier table, if priced net. | [optional] 
**gross_price_tiers** | [**List[PriceTierOutput]**](PriceTierOutput.md) | Full gross tier table, if priced gross. | [optional] 
**price_tier_mode** | [**PriceTierMode**](PriceTierMode.md) | How the tiers are billed: graduated or volume. | [optional] 
**allow_multiple** | **bool** |  | 
**interval** | [**Interval**](Interval.md) |  | [optional] 
**article_id** | **str** |  | 
**feature_links** | [**List[ArticleExtensionFeatureLinkPublic]**](ArticleExtensionFeatureLinkPublic.md) |  | [optional] 
**balance_topup_links** | [**List[ArticleBalanceTopupPublic]**](ArticleBalanceTopupPublic.md) | list of balance topups this extension provides | [optional] 
**payg_activation_links** | [**List[ArticlePaygActivationPublic]**](ArticlePaygActivationPublic.md) | list of PAYG activations this extension triggers | [optional] 
**document_links** | [**List[ArticleDocumentLinkPublicExtended]**](ArticleDocumentLinkPublicExtended.md) | list of documents this extension unlocks | [optional] 

## Example

```python
from tiru_pay_service_api.models.article_extension_public_lite import ArticleExtensionPublicLite

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleExtensionPublicLite from a JSON string
article_extension_public_lite_instance = ArticleExtensionPublicLite.from_json(json)
# print the JSON string representation of the object
print(ArticleExtensionPublicLite.to_json())

# convert the object into a dict
article_extension_public_lite_dict = article_extension_public_lite_instance.to_dict()
# create an instance of ArticleExtensionPublicLite from a dict
article_extension_public_lite_from_dict = ArticleExtensionPublicLite.from_dict(article_extension_public_lite_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



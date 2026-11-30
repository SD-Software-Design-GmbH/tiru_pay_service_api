# ArticlePublic

The ArticlePublic schema which is returned to the client.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**name** | **str** |  | 
**description** | **str** |  | [optional] 
**net_price** | **str** | Net price of the first tier, if priced net. | [optional] 
**gross_price** | **str** | Gross price of the first tier, if priced gross. | [optional] 
**net_price_tiers** | [**List[PriceTier]**](PriceTier.md) | Full net tier table, if priced net. | [optional] 
**gross_price_tiers** | [**List[PriceTier]**](PriceTier.md) | Full gross tier table, if priced gross. | [optional] 
**price_tier_mode** | [**PriceTierMode**](PriceTierMode.md) | How the tiers are billed: graduated or volume. | [optional] 
**is_subscription** | **bool** |  | 
**allow_multiple** | **bool** |  | 
**interval** | [**Interval**](Interval.md) |  | [optional] 
**min_term_periods** | **int** |  | [optional] 
**is_free_tier** | **bool** |  | [optional] [default to False]
**free_tier_fallback** | **bool** |  | [optional] [default to False]
**free_tier_requires_payment_details** | **bool** |  | [optional] [default to False]
**trial_enabled** | **bool** |  | [optional] [default to False]
**trial_duration_value** | **int** |  | [optional] 
**trial_duration_unit** | [**Interval**](Interval.md) |  | [optional] 
**trial_end_action** | [**TrialEndAction**](TrialEndAction.md) |  | [optional] 
**trial_requires_payment_details** | **bool** |  | [optional] [default to False]
**trial_reminder_days** | **int** |  | [optional] [default to 3]
**renewal_reminder_days** | **int** |  | [optional] [default to 0]
**article_category_id** | **str** |  | 
**feature_links** | [**List[ArticleFeatureLinkPublic]**](ArticleFeatureLinkPublic.md) | list of features with their values | [optional] 
**trial_feature_links** | [**List[ArticleTrialFeatureLinkPublic]**](ArticleTrialFeatureLinkPublic.md) | Trial only: feature values that replace the regular values during a Trial | [optional] 
**balance_topup_links** | [**List[ArticleBalanceTopupPublic]**](ArticleBalanceTopupPublic.md) | list of balance topups this article provides | [optional] 
**payg_activation_links** | [**List[ArticlePaygActivationPublic]**](ArticlePaygActivationPublic.md) | list of PAYG activations this article triggers | [optional] 
**document_links** | [**List[ArticleDocumentLinkPublicExtended]**](ArticleDocumentLinkPublicExtended.md) | list of documents this article unlocks | [optional] 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 
**name_translations** | **Dict[str, str]** |  | [optional] 
**description_translations** | **Dict[str, str]** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.article_public import ArticlePublic

# TODO update the JSON string below
json = "{}"
# create an instance of ArticlePublic from a JSON string
article_public_instance = ArticlePublic.from_json(json)
# print the JSON string representation of the object
print(ArticlePublic.to_json())

# convert the object into a dict
article_public_dict = article_public_instance.to_dict()
# create an instance of ArticlePublic from a dict
article_public_from_dict = ArticlePublic.from_dict(article_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



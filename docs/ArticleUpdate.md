# ArticleUpdate

The ArticleUpdate schema which is used to update an existing article.  Sending any of net_price, gross_price, net_price_tiers or gross_price_tiers replaces the article's whole price, including its net/gross mode.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**net_price** | [**NetPrice**](NetPrice.md) |  | [optional] 
**gross_price** | [**GrossPrice**](GrossPrice.md) |  | [optional] 
**net_price_tiers** | [**List[PriceTierInput]**](PriceTierInput.md) | Net price tiers by quantity. The first tier starts at 1, boundaries ascend strictly. | [optional] 
**gross_price_tiers** | [**List[PriceTierInput]**](PriceTierInput.md) | Gross (tax-included) price tiers by quantity. The first tier starts at 1, boundaries ascend strictly. | [optional] 
**price_tier_mode** | [**PriceTierMode**](PriceTierMode.md) | How tiers are billed: graduated (default) or volume. Ignored for a flat price. | [optional] 
**name** | **str** |  | [optional] 
**description** | **str** |  | [optional] 
**hidden** | **bool** |  | [optional] 
**article_category_id** | **str** |  | [optional] 
**allow_multiple** | **bool** |  | [optional] 
**interval** | [**Interval**](Interval.md) |  | [optional] 
**min_term_periods** | **int** |  | [optional] 
**free_tier_fallback** | **bool** |  | [optional] 
**free_tier_requires_payment_details** | **bool** |  | [optional] 
**trial_enabled** | **bool** |  | [optional] 
**trial_duration_value** | **int** |  | [optional] 
**trial_duration_unit** | [**Interval**](Interval.md) |  | [optional] 
**trial_end_action** | [**TrialEndAction**](TrialEndAction.md) |  | [optional] 
**trial_requires_payment_details** | **bool** |  | [optional] 
**trial_reminder_days** | **int** |  | [optional] 
**renewal_reminder_days** | **int** |  | [optional] 
**features** | [**List[ArticleCategoryCreateFeaturesInner]**](ArticleCategoryCreateFeaturesInner.md) |  | [optional] 
**trial_features** | [**List[ArticleCategoryCreateFeaturesInner]**](ArticleCategoryCreateFeaturesInner.md) | Trial only: feature values that replace the article&#39;s values during a Trial. Replaces all Trial values when set. Each feature must be one of the article&#39;s features, with the same kind. | [optional] 
**balance_topups** | [**List[ArticleBalanceTopupCreate]**](ArticleBalanceTopupCreate.md) |  | [optional] 
**name_translations** | **Dict[str, str]** |  | [optional] 
**description_translations** | **Dict[str, str]** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.article_update import ArticleUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleUpdate from a JSON string
article_update_instance = ArticleUpdate.from_json(json)
# print the JSON string representation of the object
print(ArticleUpdate.to_json())

# convert the object into a dict
article_update_dict = article_update_instance.to_dict()
# create an instance of ArticleUpdate from a dict
article_update_from_dict = ArticleUpdate.from_dict(article_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



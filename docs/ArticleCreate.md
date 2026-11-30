# ArticleCreate

The ArticleCreate schema which is used to create a new article.  Exactly one of net_price, gross_price, net_price_tiers or gross_price_tiers is required.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**description** | **str** |  | [optional] 
**hidden** | **bool** |  | [optional] [default to False]
**is_subscription** | **bool** |  | [optional] [default to False]
**allow_multiple** | **bool** |  | [optional] [default to False]
**net_price** | [**NetPrice**](NetPrice.md) |  | [optional] 
**gross_price** | [**GrossPrice**](GrossPrice.md) |  | [optional] 
**net_price_tiers** | [**List[PriceTierInput]**](PriceTierInput.md) | Net price tiers by quantity. The first tier starts at 1, boundaries ascend strictly. | [optional] 
**gross_price_tiers** | [**List[PriceTierInput]**](PriceTierInput.md) | Gross (tax-included) price tiers by quantity. The first tier starts at 1, boundaries ascend strictly. | [optional] 
**price_tier_mode** | [**PriceTierMode**](PriceTierMode.md) | How tiers are billed: graduated (default) or volume. Ignored for a flat price. | [optional] 
**article_category_id** | **str** |  | 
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
**features** | [**List[ArticleCategoryCreateFeaturesInner]**](ArticleCategoryCreateFeaturesInner.md) |  | [optional] 
**trial_features** | [**List[ArticleCategoryCreateFeaturesInner]**](ArticleCategoryCreateFeaturesInner.md) | Trial only: feature values that replace the article&#39;s values during a Trial. Each feature must be one of the article&#39;s features, with the same kind. | [optional] 
**balance_topups** | [**List[ArticleBalanceTopupCreate]**](ArticleBalanceTopupCreate.md) |  | [optional] 
**name_translations** | **Dict[str, str]** |  | [optional] 
**description_translations** | **Dict[str, str]** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.article_create import ArticleCreate

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleCreate from a JSON string
article_create_instance = ArticleCreate.from_json(json)
# print the JSON string representation of the object
print(ArticleCreate.to_json())

# convert the object into a dict
article_create_dict = article_create_instance.to_dict()
# create an instance of ArticleCreate from a dict
article_create_from_dict = ArticleCreate.from_dict(article_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# Article

An article is a product or service that can be sold to customers.  Its price is a tier table (see api.models.price_tier_models); net_price / gross_price are views of the first tier.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**deleted_at** | **datetime** |  | [optional] 
**deleted_by** | **str** |  | [optional] 
**price_tiers** | [**List[PriceTier]**](PriceTier.md) | Tier table: [{&#39;from_quantity&#39;: 1, &#39;price&#39;: &#39;4.00&#39;}, ...]. A flat price is a single tier. | [optional] 
**price_is_gross** | **bool** | Whether the tier prices are gross (tax-included). | [optional] [default to False]
**price_tier_mode** | [**PriceTierMode**](PriceTierMode.md) | How the tiers are billed: graduated or volume. | [optional] 
**name** | **str** |  | 
**description** | **str** |  | [optional] 
**hidden** | **bool** |  | [optional] [default to False]
**is_subscription** | **bool** |  | [optional] [default to False]
**allow_multiple** | **bool** |  | [optional] [default to False]
**interval** | [**Interval**](Interval.md) |  | [optional] 
**min_term_periods** | **int** | Minimum term in number of billing intervals. Only relevant for subscription articles. | [optional] 
**article_category_id** | **str** |  | 
**is_free_tier** | **bool** | Free Tier: a subscription article that costs nothing, has no term and never creates invoices. | [optional] [default to False]
**free_tier_fallback** | **bool** | Free Tier only: a customer whose paid subscription in this category expires gets this Free Tier. | [optional] [default to False]
**free_tier_requires_payment_details** | **bool** | Free Tier only: checkout requires payment details (a mandate), although nothing is charged. | [optional] [default to False]
**trial_enabled** | **bool** | Customers can start a Trial of this paid subscription article: no invoice until it ends. | [optional] [default to False]
**trial_duration_value** | **int** | Trial only: length of a Trial in trial_duration_unit. None means the Trial has no end. | [optional] 
**trial_duration_unit** | [**Interval**](Interval.md) | Trial only: unit of trial_duration_value. | [optional] 
**trial_end_action** | [**TrialEndAction**](TrialEndAction.md) | Trial only: convert to the paid subscription, fall back to the category&#39;s Free Tier or simply expire. | [optional] 
**trial_requires_payment_details** | **bool** | Trial only: checkout requires payment details. Always required with trial_end_action&#x3D;convert. | [optional] [default to False]
**trial_reminder_days** | **int** | Trial only: days before the end of a Trial the customer is reminded. 0 sends no reminder. | [optional] [default to 3]
**renewal_reminder_days** | **int** | Paid subscription only: days before a renewal the customer is reminded of it. 0 sends no reminder. | [optional] [default to 0]
**name_translations** | **Dict[str, str]** |  | [optional] 
**description_translations** | **Dict[str, str]** |  | [optional] 
**id** | **str** |  | [optional] 
**updated_at** | **datetime** |  | [optional] 
**created_at** | **datetime** |  | [optional] 
**import_external_id** | **str** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.article import Article

# TODO update the JSON string below
json = "{}"
# create an instance of Article from a JSON string
article_instance = Article.from_json(json)
# print the JSON string representation of the object
print(Article.to_json())

# convert the object into a dict
article_dict = article_instance.to_dict()
# create an instance of Article from a dict
article_from_dict = Article.from_dict(article_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



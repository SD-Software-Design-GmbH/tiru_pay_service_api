# ResponseChangeSubscriptionService


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**customer_id** | **str** |  | 
**service_id** | **str** |  | 
**article_id** | **str** |  | 
**status** | [**SubscriptionStatus**](SubscriptionStatus.md) |  | 
**interval** | [**Interval**](Interval.md) |  | 
**started_at** | **datetime** |  | 
**current_period_start** | **datetime** |  | 
**current_period_end** | **datetime** |  | 
**cancelled_at** | **datetime** |  | 
**cancellation_effective_at** | **datetime** |  | 
**user_cancellation_reason** | [**UserCancellationReason**](UserCancellationReason.md) |  | 
**internal_cancellation_reason** | [**InternalCancellationReason**](InternalCancellationReason.md) |  | 
**cancelled_by_user_id** | **str** |  | 
**mandate_id** | **str** |  | 
**mandate** | [**MandatePublicLite**](MandatePublicLite.md) |  | [optional] 
**paying_customer** | [**CustomerPublicLite**](CustomerPublicLite.md) | Customer who pays this subscription. Equal to the customer unless someone else pays. | [optional] 
**paying_customer_anonymized** | **bool** | True when the paying customer was anonymized. paying_customer is then null. | [optional] [default to False]
**viewer_role** | [**ViewerRole**](ViewerRole.md) | How the requesting customer relates to this subscription. Only set for customer-facing requests. | [optional] 
**subscription_title** | **str** |  | [optional] 
**is_trial** | **bool** |  | [optional] [default to False]
**trial_started_at** | **datetime** |  | [optional] 
**trial_ends_at** | **datetime** |  | [optional] 
**trial_end_action** | [**TrialEndAction**](TrialEndAction.md) |  | [optional] 
**is_free_tier** | **bool** | True when the subscription runs on a Free Tier article: free, no term, never renewed. | [optional] [default to False]
**is_paid** | **bool** | True when the subscription is paid for: neither in a trial nor on a free tier. Says nothing about whether it still runs; see status. | [optional] [default to True]
**testmode** | **bool** |  | 
**country_code** | **str** |  | [optional] 
**min_term_periods** | **int** |  | 
**cancelled_by_price_change_group_id** | **str** | Price change group whose consent outcome or termination right cancelled the subscription. | [optional] 
**coupon_id** | **str** |  | 
**coupon** | [**CouponPublic**](CouponPublic.md) |  | [optional] 
**currency_code** | **str** |  | [optional] 
**locked_price** | **str** | Net price of the article&#39;s first tier locked for this subscription; charged on renewal instead of the article&#39;s current price. | [optional] 
**locked_price_tiers** | [**List[PriceTier]**](PriceTier.md) | Frozen net tier table of the article. | [optional] 
**locked_price_tier_mode** | [**PriceTierMode**](PriceTierMode.md) | Billing mode of the frozen article tiers. | [optional] 
**extensions** | [**List[SubscriptionExtensionLinkPublic]**](SubscriptionExtensionLinkPublic.md) |  | [optional] [default to []]
**customer** | [**CustomerPublic**](CustomerPublic.md) |  | [optional] 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 
**subscription_id** | **str** |  | 
**new_article_id** | **str** |  | 
**new_coupon_id** | **str** |  | [optional] 
**new_coupon** | [**CouponPublicLite**](CouponPublicLite.md) |  | [optional] 
**extension_links** | [**List[SubscriptionPendingChangeExtensionLinkPublic]**](SubscriptionPendingChangeExtensionLinkPublic.md) |  | [optional] [default to []]
**new_paying_customer_id** | **str** | Customer who pays from the next renewal on, if a paying customer change is scheduled. | [optional] 
**effective_at** | **datetime** |  | 

## Example

```python
from tiru_pay_service_api.models.response_change_subscription_service import ResponseChangeSubscriptionService

# TODO update the JSON string below
json = "{}"
# create an instance of ResponseChangeSubscriptionService from a JSON string
response_change_subscription_service_instance = ResponseChangeSubscriptionService.from_json(json)
# print the JSON string representation of the object
print(ResponseChangeSubscriptionService.to_json())

# convert the object into a dict
response_change_subscription_service_dict = response_change_subscription_service_instance.to_dict()
# create an instance of ResponseChangeSubscriptionService from a dict
response_change_subscription_service_from_dict = ResponseChangeSubscriptionService.from_dict(response_change_subscription_service_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



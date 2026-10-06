# SubscriptionPublic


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
**testmode** | **bool** |  | 
**country_code** | **str** |  | [optional] 
**min_term_periods** | **int** |  | 
**coupon_id** | **str** |  | 
**coupon** | [**CouponPublic**](CouponPublic.md) |  | [optional] 
**currency_code** | **str** |  | [optional] 
**locked_article_price** | **str** | Net price of the article locked for this subscription; charged on renewal instead of the article&#39;s current price. | [optional] 
**extensions** | [**List[SubscriptionExtensionLinkPublic]**](SubscriptionExtensionLinkPublic.md) |  | [optional] [default to []]
**customer** | [**CustomerPublic**](CustomerPublic.md) |  | [optional] 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 

## Example

```python
from tiru_pay_service_api.models.subscription_public import SubscriptionPublic

# TODO update the JSON string below
json = "{}"
# create an instance of SubscriptionPublic from a JSON string
subscription_public_instance = SubscriptionPublic.from_json(json)
# print the JSON string representation of the object
print(SubscriptionPublic.to_json())

# convert the object into a dict
subscription_public_dict = subscription_public_instance.to_dict()
# create an instance of SubscriptionPublic from a dict
subscription_public_from_dict = SubscriptionPublic.from_dict(subscription_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



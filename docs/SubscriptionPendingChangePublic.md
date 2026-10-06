# SubscriptionPendingChangePublic


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**subscription_id** | **str** |  | 
**new_article_id** | **str** |  | 
**new_coupon_id** | **str** |  | [optional] 
**new_coupon** | [**CouponPublicLite**](CouponPublicLite.md) |  | [optional] 
**extension_links** | [**List[SubscriptionPendingChangeExtensionLinkPublic]**](SubscriptionPendingChangeExtensionLinkPublic.md) |  | [optional] [default to []]
**new_paying_customer_id** | **str** | Customer who pays from the next renewal on, if a paying customer change is scheduled. | [optional] 
**effective_at** | **datetime** |  | 
**created_at** | **datetime** |  | 

## Example

```python
from tiru_pay_service_api.models.subscription_pending_change_public import SubscriptionPendingChangePublic

# TODO update the JSON string below
json = "{}"
# create an instance of SubscriptionPendingChangePublic from a JSON string
subscription_pending_change_public_instance = SubscriptionPendingChangePublic.from_json(json)
# print the JSON string representation of the object
print(SubscriptionPendingChangePublic.to_json())

# convert the object into a dict
subscription_pending_change_public_dict = subscription_pending_change_public_instance.to_dict()
# create an instance of SubscriptionPendingChangePublic from a dict
subscription_pending_change_public_from_dict = SubscriptionPendingChangePublic.from_dict(subscription_pending_change_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# PendingPriceChangePublic

Public representation of a pending price change for a customer/order.  The customer view (user router) additionally populates subscription_previews, termination_right and the totals, and filters `changes` down to the items that actually affect the customer.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**consent** | [**PriceChangeConsentPublicLite**](PriceChangeConsentPublicLite.md) |  | 
**group** | [**PriceChangeGroupPublicLite**](PriceChangeGroupPublicLite.md) |  | 
**changes** | [**List[ScheduledPriceChangePublic]**](ScheduledPriceChangePublic.md) |  | [optional] 
**affected_subscriptions** | [**List[SubscriptionPublic]**](SubscriptionPublic.md) |  | [optional] 
**subscription_previews** | [**List[SubscriptionPriceChangePreview]**](SubscriptionPriceChangePreview.md) |  | [optional] 
**termination_right** | [**TerminationRightInfo**](TerminationRightInfo.md) |  | [optional] 
**total_current_price** | [**PriceAmount**](PriceAmount.md) |  | [optional] 
**total_new_price** | [**PriceAmount**](PriceAmount.md) |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.pending_price_change_public import PendingPriceChangePublic

# TODO update the JSON string below
json = "{}"
# create an instance of PendingPriceChangePublic from a JSON string
pending_price_change_public_instance = PendingPriceChangePublic.from_json(json)
# print the JSON string representation of the object
print(PendingPriceChangePublic.to_json())

# convert the object into a dict
pending_price_change_public_dict = pending_price_change_public_instance.to_dict()
# create an instance of PendingPriceChangePublic from a dict
pending_price_change_public_from_dict = PendingPriceChangePublic.from_dict(pending_price_change_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



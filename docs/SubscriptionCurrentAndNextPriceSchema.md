# SubscriptionCurrentAndNextPriceSchema

Schema for returning the current and next price

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**current_price** | **str** |  | [optional] 
**next_price** | **str** |  | [optional] 
**next_price_outstanding_price_changes_applied** | **str** | The price that would be applied on the next renewal if outstanding price changes are applied now. Differs from next_price if there&#39;s a price change that is still outstanding. | [optional] 
**price_change_applies_at** | **datetime** | When the next price (including any outstanding price changes) would take effect. Null if no price change is scheduled or outstanding. | [optional] 
**price_change** | [**PriceChangeGroupPublicLite**](PriceChangeGroupPublicLite.md) |  | [optional] 
**subscription_pending_change** | [**SubscriptionPendingChangePublic**](SubscriptionPendingChangePublic.md) |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.subscription_current_and_next_price_schema import SubscriptionCurrentAndNextPriceSchema

# TODO update the JSON string below
json = "{}"
# create an instance of SubscriptionCurrentAndNextPriceSchema from a JSON string
subscription_current_and_next_price_schema_instance = SubscriptionCurrentAndNextPriceSchema.from_json(json)
# print the JSON string representation of the object
print(SubscriptionCurrentAndNextPriceSchema.to_json())

# convert the object into a dict
subscription_current_and_next_price_schema_dict = subscription_current_and_next_price_schema_instance.to_dict()
# create an instance of SubscriptionCurrentAndNextPriceSchema from a dict
subscription_current_and_next_price_schema_from_dict = SubscriptionCurrentAndNextPriceSchema.from_dict(subscription_current_and_next_price_schema_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



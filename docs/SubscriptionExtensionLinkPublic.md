# SubscriptionExtensionLinkPublic

Public view of one active extension line on a subscription.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**article_extension_id** | **str** |  | 
**quantity** | **str** |  | 
**locked_price** | **str** | Frozen net price per unit of the first tier. | [optional] 
**locked_price_tiers** | [**List[PriceTierOutput]**](PriceTierOutput.md) | Frozen net tier table. | [optional] 
**locked_price_tier_mode** | [**PriceTierMode**](PriceTierMode.md) | Billing mode of the frozen tiers. | [optional] 

## Example

```python
from tiru_pay_service_api.models.subscription_extension_link_public import SubscriptionExtensionLinkPublic

# TODO update the JSON string below
json = "{}"
# create an instance of SubscriptionExtensionLinkPublic from a JSON string
subscription_extension_link_public_instance = SubscriptionExtensionLinkPublic.from_json(json)
# print the JSON string representation of the object
print(SubscriptionExtensionLinkPublic.to_json())

# convert the object into a dict
subscription_extension_link_public_dict = subscription_extension_link_public_instance.to_dict()
# create an instance of SubscriptionExtensionLinkPublic from a dict
subscription_extension_link_public_from_dict = SubscriptionExtensionLinkPublic.from_dict(subscription_extension_link_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



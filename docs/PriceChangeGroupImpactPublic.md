# PriceChangeGroupImpactPublic

Who a price change group affects, its revenue effect and its consent progress.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**group_id** | **str** |  | 
**mode** | [**PriceChangeImpactMode**](PriceChangeImpactMode.md) |  | 
**affected_subscriptions** | **int** | Subscriptions whose price or PAYG terms change. | 
**affected_customers** | **int** | Customers who decide about the change: payers of affected subscriptions and PAYG customers. Equals the number of consents once published (except without consents). | 
**payg_customers** | **int** |  | [optional] [default to 0]
**consents** | [**ConsentCounts**](ConsentCounts.md) |  | 
**cancelled_subscriptions** | **int** | Subscriptions the group&#39;s consents or termination rights cancelled. | 
**revenue** | [**List[RevenueImpact]**](RevenueImpact.md) | Per currency, without conversion. Empty once the group is completed or cancelled. | 
**revenue_status** | [**RevenueStatus**](RevenueStatus.md) | &#x60;calculating&#x60; while the revenue is computed in the background; &#x60;revenue&#x60; is empty until then. | [optional] 
**revenue_skipped_subscriptions** | **int** | Active affected subscriptions left out of the revenue because their next renewal cannot be priced, e.g. the item is no longer available in their country. | [optional] [default to 0]
**by_country** | [**List[CountryImpact]**](CountryImpact.md) |  | 
**by_item** | [**List[ItemImpact]**](ItemImpact.md) |  | 

## Example

```python
from tiru_pay_service_api.models.price_change_group_impact_public import PriceChangeGroupImpactPublic

# TODO update the JSON string below
json = "{}"
# create an instance of PriceChangeGroupImpactPublic from a JSON string
price_change_group_impact_public_instance = PriceChangeGroupImpactPublic.from_json(json)
# print the JSON string representation of the object
print(PriceChangeGroupImpactPublic.to_json())

# convert the object into a dict
price_change_group_impact_public_dict = price_change_group_impact_public_instance.to_dict()
# create an instance of PriceChangeGroupImpactPublic from a dict
price_change_group_impact_public_from_dict = PriceChangeGroupImpactPublic.from_dict(price_change_group_impact_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



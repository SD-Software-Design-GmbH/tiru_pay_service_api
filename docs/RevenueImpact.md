# RevenueImpact

Monthly net recurring revenue of the affected active subscriptions in one currency.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**currency** | **str** |  | 
**current_monthly_net** | **str** | What the subscriptions renew at without the price change. | 
**new_monthly_net** | **str** | What they renew at once the price change applies. | 

## Example

```python
from tiru_pay_service_api.models.revenue_impact import RevenueImpact

# TODO update the JSON string below
json = "{}"
# create an instance of RevenueImpact from a JSON string
revenue_impact_instance = RevenueImpact.from_json(json)
# print the JSON string representation of the object
print(RevenueImpact.to_json())

# convert the object into a dict
revenue_impact_dict = revenue_impact_instance.to_dict()
# create an instance of RevenueImpact from a dict
revenue_impact_from_dict = RevenueImpact.from_dict(revenue_impact_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



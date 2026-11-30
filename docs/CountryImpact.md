# CountryImpact

The impact of a price change group in one country.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**country_code** | **str** |  | 
**affected_subscriptions** | **int** |  | [optional] [default to 0]
**affected_customers** | **int** |  | [optional] [default to 0]
**payg_customers** | **int** | Customers whose PAYG prices or conditions change. | [optional] [default to 0]
**consents** | [**ConsentCounts**](ConsentCounts.md) |  | [optional] 
**cancelled_subscriptions** | **int** |  | [optional] [default to 0]
**revenue** | [**List[RevenueImpact]**](RevenueImpact.md) |  | [optional] [default to []]
**changes** | [**List[CountryPriceDelta]**](CountryPriceDelta.md) |  | [optional] [default to []]

## Example

```python
from tiru_pay_service_api.models.country_impact import CountryImpact

# TODO update the JSON string below
json = "{}"
# create an instance of CountryImpact from a JSON string
country_impact_instance = CountryImpact.from_json(json)
# print the JSON string representation of the object
print(CountryImpact.to_json())

# convert the object into a dict
country_impact_dict = country_impact_instance.to_dict()
# create an instance of CountryImpact from a dict
country_impact_from_dict = CountryImpact.from_dict(country_impact_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



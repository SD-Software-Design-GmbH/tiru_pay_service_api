# CountryPublic

Schema for returning a country.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**country_code** | **str** |  | 
**name** | **str** |  | 
**flag** | **str** |  | 
**currency_code** | **str** |  | 

## Example

```python
from tiru_pay_service_api.models.country_public import CountryPublic

# TODO update the JSON string below
json = "{}"
# create an instance of CountryPublic from a JSON string
country_public_instance = CountryPublic.from_json(json)
# print the JSON string representation of the object
print(CountryPublic.to_json())

# convert the object into a dict
country_public_dict = country_public_instance.to_dict()
# create an instance of CountryPublic from a dict
country_public_from_dict = CountryPublic.from_dict(country_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



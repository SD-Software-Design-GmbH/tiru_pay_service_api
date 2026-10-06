# CountryPublicExtended

Schema for returning a country with translations.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**country_code** | **str** |  | 
**name** | **str** |  | 
**flag** | **str** |  | 
**currency_code** | **str** |  | 
**name_translations** | **Dict[str, str]** |  | 

## Example

```python
from tiru_pay_service_api.models.country_public_extended import CountryPublicExtended

# TODO update the JSON string below
json = "{}"
# create an instance of CountryPublicExtended from a JSON string
country_public_extended_instance = CountryPublicExtended.from_json(json)
# print the JSON string representation of the object
print(CountryPublicExtended.to_json())

# convert the object into a dict
country_public_extended_dict = country_public_extended_instance.to_dict()
# create an instance of CountryPublicExtended from a dict
country_public_extended_from_dict = CountryPublicExtended.from_dict(country_public_extended_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# MollieStatusResponse

Response schema for the Mollie connection status endpoint, indicating whether the service is connected and the account status if available.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**connected** | **bool** |  | 
**account_status** | **str** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.mollie_status_response import MollieStatusResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MollieStatusResponse from a JSON string
mollie_status_response_instance = MollieStatusResponse.from_json(json)
# print the JSON string representation of the object
print(MollieStatusResponse.to_json())

# convert the object into a dict
mollie_status_response_dict = mollie_status_response_instance.to_dict()
# create an instance of MollieStatusResponse from a dict
mollie_status_response_from_dict = MollieStatusResponse.from_dict(mollie_status_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



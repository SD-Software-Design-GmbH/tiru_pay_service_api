# ExchangeTokenRequest

Represents a request to exchange an external JWT token for a TiruPay JWT token.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**token** | **str** |  | 
**service_id** | **str** |  | 

## Example

```python
from tiru_pay_service_api.models.exchange_token_request import ExchangeTokenRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ExchangeTokenRequest from a JSON string
exchange_token_request_instance = ExchangeTokenRequest.from_json(json)
# print the JSON string representation of the object
print(ExchangeTokenRequest.to_json())

# convert the object into a dict
exchange_token_request_dict = exchange_token_request_instance.to_dict()
# create an instance of ExchangeTokenRequest from a dict
exchange_token_request_from_dict = ExchangeTokenRequest.from_dict(exchange_token_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



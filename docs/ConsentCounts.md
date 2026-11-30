# ConsentCounts

Consents of a price change group by status.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pending** | **int** |  | [optional] [default to 0]
**accepted** | **int** |  | [optional] [default to 0]
**rejected** | **int** |  | [optional] [default to 0]
**auto_applied** | **int** |  | [optional] [default to 0]

## Example

```python
from tiru_pay_service_api.models.consent_counts import ConsentCounts

# TODO update the JSON string below
json = "{}"
# create an instance of ConsentCounts from a JSON string
consent_counts_instance = ConsentCounts.from_json(json)
# print the JSON string representation of the object
print(ConsentCounts.to_json())

# convert the object into a dict
consent_counts_dict = consent_counts_instance.to_dict()
# create an instance of ConsentCounts from a dict
consent_counts_from_dict = ConsentCounts.from_dict(consent_counts_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# TaxExportJobResponse

Response schema for a queued tax export job.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**job_id** | **str** | RQ job ID to poll for status | 
**status** | **str** | Initial job status | [optional] [default to 'queued']

## Example

```python
from tiru_pay_service_api.models.tax_export_job_response import TaxExportJobResponse

# TODO update the JSON string below
json = "{}"
# create an instance of TaxExportJobResponse from a JSON string
tax_export_job_response_instance = TaxExportJobResponse.from_json(json)
# print the JSON string representation of the object
print(TaxExportJobResponse.to_json())

# convert the object into a dict
tax_export_job_response_dict = tax_export_job_response_instance.to_dict()
# create an instance of TaxExportJobResponse from a dict
tax_export_job_response_from_dict = TaxExportJobResponse.from_dict(tax_export_job_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



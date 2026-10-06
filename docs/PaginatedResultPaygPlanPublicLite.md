# PaginatedResultPaygPlanPublicLite


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **int** | Number of available items in the database following given criteria | 
**items** | [**List[PaygPlanPublicLite]**](PaygPlanPublicLite.md) | list of items returned in the response following given criteria | 

## Example

```python
from tiru_pay_service_api.models.paginated_result_payg_plan_public_lite import PaginatedResultPaygPlanPublicLite

# TODO update the JSON string below
json = "{}"
# create an instance of PaginatedResultPaygPlanPublicLite from a JSON string
paginated_result_payg_plan_public_lite_instance = PaginatedResultPaygPlanPublicLite.from_json(json)
# print the JSON string representation of the object
print(PaginatedResultPaygPlanPublicLite.to_json())

# convert the object into a dict
paginated_result_payg_plan_public_lite_dict = paginated_result_payg_plan_public_lite_instance.to_dict()
# create an instance of PaginatedResultPaygPlanPublicLite from a dict
paginated_result_payg_plan_public_lite_from_dict = PaginatedResultPaygPlanPublicLite.from_dict(paginated_result_payg_plan_public_lite_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



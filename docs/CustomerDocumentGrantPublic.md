# CustomerDocumentGrantPublic


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**customer_id** | **str** |  | 
**article_document_version_id** | **str** |  | 
**order_id** | **str** |  | 
**granted_at** | **datetime** |  | 
**expires_at** | **datetime** |  | 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 
**deleted_at** | **datetime** |  | 

## Example

```python
from tiru_pay_service_api.models.customer_document_grant_public import CustomerDocumentGrantPublic

# TODO update the JSON string below
json = "{}"
# create an instance of CustomerDocumentGrantPublic from a JSON string
customer_document_grant_public_instance = CustomerDocumentGrantPublic.from_json(json)
# print the JSON string representation of the object
print(CustomerDocumentGrantPublic.to_json())

# convert the object into a dict
customer_document_grant_public_dict = customer_document_grant_public_instance.to_dict()
# create an instance of CustomerDocumentGrantPublic from a dict
customer_document_grant_public_from_dict = CustomerDocumentGrantPublic.from_dict(customer_document_grant_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



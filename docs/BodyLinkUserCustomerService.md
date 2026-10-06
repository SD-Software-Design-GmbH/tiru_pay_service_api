# BodyLinkUserCustomerService


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**customer_id** | **str** | Customer to link | 

## Example

```python
from tiru_pay_service_api.models.body_link_user_customer_service import BodyLinkUserCustomerService

# TODO update the JSON string below
json = "{}"
# create an instance of BodyLinkUserCustomerService from a JSON string
body_link_user_customer_service_instance = BodyLinkUserCustomerService.from_json(json)
# print the JSON string representation of the object
print(BodyLinkUserCustomerService.to_json())

# convert the object into a dict
body_link_user_customer_service_dict = body_link_user_customer_service_instance.to_dict()
# create an instance of BodyLinkUserCustomerService from a dict
body_link_user_customer_service_from_dict = BodyLinkUserCustomerService.from_dict(body_link_user_customer_service_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



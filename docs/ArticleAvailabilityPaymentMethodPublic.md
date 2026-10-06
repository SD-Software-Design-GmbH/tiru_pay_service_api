# ArticleAvailabilityPaymentMethodPublic

Schema for returning an ArticleAvailabilityPaymentMethod.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**article_availability_id** | **str** |  | 
**payment_method_id** | **str** |  | 
**is_enabled** | **bool** |  | 
**created_at** | **datetime** |  | 

## Example

```python
from tiru_pay_service_api.models.article_availability_payment_method_public import ArticleAvailabilityPaymentMethodPublic

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleAvailabilityPaymentMethodPublic from a JSON string
article_availability_payment_method_public_instance = ArticleAvailabilityPaymentMethodPublic.from_json(json)
# print the JSON string representation of the object
print(ArticleAvailabilityPaymentMethodPublic.to_json())

# convert the object into a dict
article_availability_payment_method_public_dict = article_availability_payment_method_public_instance.to_dict()
# create an instance of ArticleAvailabilityPaymentMethodPublic from a dict
article_availability_payment_method_public_from_dict = ArticleAvailabilityPaymentMethodPublic.from_dict(article_availability_payment_method_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



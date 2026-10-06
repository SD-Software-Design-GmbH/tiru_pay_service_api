# ArticleAvailabilityCreate

Schema for creating an article availability.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**article_id** | **str** |  | [optional] 
**article_extension_id** | **str** |  | [optional] 
**tax_category_id** | **str** |  | 
**net_price** | [**NetPrice**](NetPrice.md) |  | [optional] 
**gross_price** | [**GrossPrice**](GrossPrice.md) |  | [optional] 
**currency** | **str** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.article_availability_create import ArticleAvailabilityCreate

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleAvailabilityCreate from a JSON string
article_availability_create_instance = ArticleAvailabilityCreate.from_json(json)
# print the JSON string representation of the object
print(ArticleAvailabilityCreate.to_json())

# convert the object into a dict
article_availability_create_dict = article_availability_create_instance.to_dict()
# create an instance of ArticleAvailabilityCreate from a dict
article_availability_create_from_dict = ArticleAvailabilityCreate.from_dict(article_availability_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



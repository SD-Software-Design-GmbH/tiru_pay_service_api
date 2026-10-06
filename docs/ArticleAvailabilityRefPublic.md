# ArticleAvailabilityRefPublic

Schema for returning an article availability.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**article_id** | **str** |  | 
**article_extension_id** | **str** |  | 
**tax_category_id** | **str** |  | 
**country_code** | **str** |  | 
**currency** | **str** |  | 

## Example

```python
from tiru_pay_service_api.models.article_availability_ref_public import ArticleAvailabilityRefPublic

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleAvailabilityRefPublic from a JSON string
article_availability_ref_public_instance = ArticleAvailabilityRefPublic.from_json(json)
# print the JSON string representation of the object
print(ArticleAvailabilityRefPublic.to_json())

# convert the object into a dict
article_availability_ref_public_dict = article_availability_ref_public_instance.to_dict()
# create an instance of ArticleAvailabilityRefPublic from a dict
article_availability_ref_public_from_dict = ArticleAvailabilityRefPublic.from_dict(article_availability_ref_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



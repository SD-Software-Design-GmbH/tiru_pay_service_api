# PaginatedResultArticleAvailabilityPublic


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **int** | Number of available items in the database following given criteria | 
**items** | [**List[ArticleAvailabilityPublic]**](ArticleAvailabilityPublic.md) | list of items returned in the response following given criteria | 

## Example

```python
from tiru_pay_service_api.models.paginated_result_article_availability_public import PaginatedResultArticleAvailabilityPublic

# TODO update the JSON string below
json = "{}"
# create an instance of PaginatedResultArticleAvailabilityPublic from a JSON string
paginated_result_article_availability_public_instance = PaginatedResultArticleAvailabilityPublic.from_json(json)
# print the JSON string representation of the object
print(PaginatedResultArticleAvailabilityPublic.to_json())

# convert the object into a dict
paginated_result_article_availability_public_dict = paginated_result_article_availability_public_instance.to_dict()
# create an instance of PaginatedResultArticleAvailabilityPublic from a dict
paginated_result_article_availability_public_from_dict = PaginatedResultArticleAvailabilityPublic.from_dict(paginated_result_article_availability_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



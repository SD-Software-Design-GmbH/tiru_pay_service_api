# ArticleDocumentCreate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**description** | **str** |  | [optional] 
**service_id** | **str** |  | 
**grant_validity_days** | **int** |  | [optional] 
**replace_on_new_version** | **bool** |  | [optional] [default to False]

## Example

```python
from tiru_pay_service_api.models.article_document_create import ArticleDocumentCreate

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleDocumentCreate from a JSON string
article_document_create_instance = ArticleDocumentCreate.from_json(json)
# print the JSON string representation of the object
print(ArticleDocumentCreate.to_json())

# convert the object into a dict
article_document_create_dict = article_document_create_instance.to_dict()
# create an instance of ArticleDocumentCreate from a dict
article_document_create_from_dict = ArticleDocumentCreate.from_dict(article_document_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



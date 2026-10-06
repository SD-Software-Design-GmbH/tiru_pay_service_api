# ArticleDocumentVersionCreate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**version** | **str** |  | 
**file_id** | **str** |  | 

## Example

```python
from tiru_pay_service_api.models.article_document_version_create import ArticleDocumentVersionCreate

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleDocumentVersionCreate from a JSON string
article_document_version_create_instance = ArticleDocumentVersionCreate.from_json(json)
# print the JSON string representation of the object
print(ArticleDocumentVersionCreate.to_json())

# convert the object into a dict
article_document_version_create_dict = article_document_version_create_instance.to_dict()
# create an instance of ArticleDocumentVersionCreate from a dict
article_document_version_create_from_dict = ArticleDocumentVersionCreate.from_dict(article_document_version_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



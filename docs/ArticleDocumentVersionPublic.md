# ArticleDocumentVersionPublic


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**article_document_id** | **str** |  | 
**version** | **str** |  | 
**file_id** | **str** |  | 
**previous_version_id** | **str** |  | 
**is_current** | **bool** |  | 
**created_at** | **datetime** |  | 

## Example

```python
from tiru_pay_service_api.models.article_document_version_public import ArticleDocumentVersionPublic

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleDocumentVersionPublic from a JSON string
article_document_version_public_instance = ArticleDocumentVersionPublic.from_json(json)
# print the JSON string representation of the object
print(ArticleDocumentVersionPublic.to_json())

# convert the object into a dict
article_document_version_public_dict = article_document_version_public_instance.to_dict()
# create an instance of ArticleDocumentVersionPublic from a dict
article_document_version_public_from_dict = ArticleDocumentVersionPublic.from_dict(article_document_version_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



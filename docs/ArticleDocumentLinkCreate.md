# ArticleDocumentLinkCreate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**article_id** | **str** |  | [optional] 
**article_extension_id** | **str** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.article_document_link_create import ArticleDocumentLinkCreate

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleDocumentLinkCreate from a JSON string
article_document_link_create_instance = ArticleDocumentLinkCreate.from_json(json)
# print the JSON string representation of the object
print(ArticleDocumentLinkCreate.to_json())

# convert the object into a dict
article_document_link_create_dict = article_document_link_create_instance.to_dict()
# create an instance of ArticleDocumentLinkCreate from a dict
article_document_link_create_from_dict = ArticleDocumentLinkCreate.from_dict(article_document_link_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



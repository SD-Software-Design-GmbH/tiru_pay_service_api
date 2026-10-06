# ArticleDocumentLinkPublic


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**article_document_id** | **str** |  | 
**article_id** | **str** |  | 
**article_extension_id** | **str** |  | 
**source_article_change_group_id** | **str** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.article_document_link_public import ArticleDocumentLinkPublic

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleDocumentLinkPublic from a JSON string
article_document_link_public_instance = ArticleDocumentLinkPublic.from_json(json)
# print the JSON string representation of the object
print(ArticleDocumentLinkPublic.to_json())

# convert the object into a dict
article_document_link_public_dict = article_document_link_public_instance.to_dict()
# create an instance of ArticleDocumentLinkPublic from a dict
article_document_link_public_from_dict = ArticleDocumentLinkPublic.from_dict(article_document_link_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



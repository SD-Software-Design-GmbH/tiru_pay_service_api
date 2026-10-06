# ArticleDocumentLinkPublicExtended

Extended version of ArticleDocumentLinkPublic with the linked document embedded, so a frontend can list an article's/extension's documents without a separate lookup per link.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**article_document_id** | **str** |  | 
**article_id** | **str** |  | 
**article_extension_id** | **str** |  | 
**source_article_change_group_id** | **str** |  | [optional] 
**article_document** | [**ArticleDocumentPublicLite**](ArticleDocumentPublicLite.md) |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.article_document_link_public_extended import ArticleDocumentLinkPublicExtended

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleDocumentLinkPublicExtended from a JSON string
article_document_link_public_extended_instance = ArticleDocumentLinkPublicExtended.from_json(json)
# print the JSON string representation of the object
print(ArticleDocumentLinkPublicExtended.to_json())

# convert the object into a dict
article_document_link_public_extended_dict = article_document_link_public_extended_instance.to_dict()
# create an instance of ArticleDocumentLinkPublicExtended from a dict
article_document_link_public_extended_from_dict = ArticleDocumentLinkPublicExtended.from_dict(article_document_link_public_extended_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



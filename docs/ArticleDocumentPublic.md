# ArticleDocumentPublic


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**name** | **str** |  | 
**description** | **str** |  | 
**service_id** | **str** |  | 
**grant_validity_days** | **int** |  | 
**replace_on_new_version** | **bool** |  | 
**created_at** | **datetime** |  | 
**updated_at** | **datetime** |  | 

## Example

```python
from tiru_pay_service_api.models.article_document_public import ArticleDocumentPublic

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleDocumentPublic from a JSON string
article_document_public_instance = ArticleDocumentPublic.from_json(json)
# print the JSON string representation of the object
print(ArticleDocumentPublic.to_json())

# convert the object into a dict
article_document_public_dict = article_document_public_instance.to_dict()
# create an instance of ArticleDocumentPublic from a dict
article_document_public_from_dict = ArticleDocumentPublic.from_dict(article_document_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



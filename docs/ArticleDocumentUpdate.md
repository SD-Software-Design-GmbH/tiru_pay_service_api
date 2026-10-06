# ArticleDocumentUpdate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**description** | **str** |  | [optional] 
**grant_validity_days** | **int** |  | [optional] 
**replace_on_new_version** | **bool** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.article_document_update import ArticleDocumentUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleDocumentUpdate from a JSON string
article_document_update_instance = ArticleDocumentUpdate.from_json(json)
# print the JSON string representation of the object
print(ArticleDocumentUpdate.to_json())

# convert the object into a dict
article_document_update_dict = article_document_update_instance.to_dict()
# create an instance of ArticleDocumentUpdate from a dict
article_document_update_from_dict = ArticleDocumentUpdate.from_dict(article_document_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



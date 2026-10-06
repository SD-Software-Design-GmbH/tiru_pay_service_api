# ArticlePaygActivationCreate

Schema for creating an ArticlePaygActivation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**article_id** | **str** |  | [optional] 
**article_extension_id** | **str** |  | [optional] 
**payg_plan_id** | **str** |  | 

## Example

```python
from tiru_pay_service_api.models.article_payg_activation_create import ArticlePaygActivationCreate

# TODO update the JSON string below
json = "{}"
# create an instance of ArticlePaygActivationCreate from a JSON string
article_payg_activation_create_instance = ArticlePaygActivationCreate.from_json(json)
# print the JSON string representation of the object
print(ArticlePaygActivationCreate.to_json())

# convert the object into a dict
article_payg_activation_create_dict = article_payg_activation_create_instance.to_dict()
# create an instance of ArticlePaygActivationCreate from a dict
article_payg_activation_create_from_dict = ArticlePaygActivationCreate.from_dict(article_payg_activation_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



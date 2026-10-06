# ArticlePaygActivationPublic

Schema for returning ArticlePaygActivation information.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** |  | 
**article_id** | **str** |  | 
**article_extension_id** | **str** |  | 
**payg_plan_id** | **str** |  | 

## Example

```python
from tiru_pay_service_api.models.article_payg_activation_public import ArticlePaygActivationPublic

# TODO update the JSON string below
json = "{}"
# create an instance of ArticlePaygActivationPublic from a JSON string
article_payg_activation_public_instance = ArticlePaygActivationPublic.from_json(json)
# print the JSON string representation of the object
print(ArticlePaygActivationPublic.to_json())

# convert the object into a dict
article_payg_activation_public_dict = article_payg_activation_public_instance.to_dict()
# create an instance of ArticlePaygActivationPublic from a dict
article_payg_activation_public_from_dict = ArticlePaygActivationPublic.from_dict(article_payg_activation_public_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



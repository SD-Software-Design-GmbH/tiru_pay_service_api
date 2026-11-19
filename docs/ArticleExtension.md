# ArticleExtension

An article extension is an additional article that can be added to an existing article.  Its price is a tier table (see api.models.price_tier_models); net_price / gross_price are views of the first tier.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**deleted_at** | **datetime** |  | [optional] 
**deleted_by** | **str** |  | [optional] 
**price_tiers** | [**List[PriceTierOutput]**](PriceTierOutput.md) | Tier table: [{&#39;from_quantity&#39;: 1, &#39;price&#39;: &#39;4.00&#39;}, ...]. A flat price is a single tier. | [optional] 
**price_is_gross** | **bool** | Whether the tier prices are gross (tax-included). | [optional] [default to False]
**price_tier_mode** | [**PriceTierMode**](PriceTierMode.md) | How the tiers are billed: graduated or volume. | [optional] 
**name** | **str** |  | 
**description** | **str** |  | [optional] 
**allow_multiple** | **bool** |  | [optional] [default to False]
**hidden** | **bool** |  | [optional] [default to False]
**created_at** | **datetime** |  | [optional] 
**article_id** | **str** |  | 
**name_translations** | **Dict[str, str]** |  | [optional] 
**description_translations** | **Dict[str, str]** |  | [optional] 
**id** | **str** |  | [optional] 
**updated_at** | **datetime** |  | [optional] 
**import_external_id** | **str** |  | [optional] 

## Example

```python
from tiru_pay_service_api.models.article_extension import ArticleExtension

# TODO update the JSON string below
json = "{}"
# create an instance of ArticleExtension from a JSON string
article_extension_instance = ArticleExtension.from_json(json)
# print the JSON string representation of the object
print(ArticleExtension.to_json())

# convert the object into a dict
article_extension_dict = article_extension_instance.to_dict()
# create an instance of ArticleExtension from a dict
article_extension_from_dict = ArticleExtension.from_dict(article_extension_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# tiru_pay_service_api.DefaultApi

All URIs are relative to *http://host.docker.internal:8100/service*

Method | HTTP request | Description
------------- | ------------- | -------------
[**update_webhookupdate_post**](DefaultApi.md#update_webhookupdate_post) | **POST** /update | Update Webhook


# **update_webhookupdate_post**
> object update_webhookupdate_post(x_signature, webhook)

Update Webhook

When a webhook from TiruPay to your service is invoked, this webhook is sent

### Example


```python
import tiru_pay_service_api
from tiru_pay_service_api.models.webhook import Webhook
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)


# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.DefaultApi(api_client)
    x_signature = 'x_signature_example' # str | 
    webhook = tiru_pay_service_api.Webhook() # Webhook | 

    try:
        # Update Webhook
        api_response = api_instance.update_webhookupdate_post(x_signature, webhook)
        print("The response of DefaultApi->update_webhookupdate_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->update_webhookupdate_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **x_signature** | **str**|  | 
 **webhook** | [**Webhook**](Webhook.md)|  | 

### Return type

**object**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


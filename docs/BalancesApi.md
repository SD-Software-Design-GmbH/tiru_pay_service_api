# tiru_pay_service_api.BalancesApi

All URIs are relative to *http://host.docker.internal:8100/service*

Method | HTTP request | Description
------------- | ------------- | -------------
[**activate_payg_service**](BalancesApi.md#activate_payg_service) | **POST** /balances/items/{balance_id}/activate-payg | Activate Payg For Balance
[**cancel_reserved_balance_usage_service**](BalancesApi.md#cancel_reserved_balance_usage_service) | **POST** /balances/usages/{usage_id}/cancel | Cancel Reserved Balance Usage
[**check_balance_isufficient_service**](BalancesApi.md#check_balance_isufficient_service) | **GET** /balances/usages/check | Check Balance Is Sufficient
[**complete_reserved_balance_usage_service**](BalancesApi.md#complete_reserved_balance_usage_service) | **POST** /balances/usages/{usage_id}/complete | Complete Reserved Balance Usage
[**create_article_payg_activation_service**](BalancesApi.md#create_article_payg_activation_service) | **POST** /balances/article-payg-activations | Create Article Payg Activation
[**create_balance_service**](BalancesApi.md#create_balance_service) | **POST** /balances/items | Create Balance
[**create_balance_type_service**](BalancesApi.md#create_balance_type_service) | **POST** /balances/types | Create Balance Type
[**create_balance_usage_category_service**](BalancesApi.md#create_balance_usage_category_service) | **POST** /balances/usage-categories | Create Balance Usage Category
[**create_balance_usage_service**](BalancesApi.md#create_balance_usage_service) | **POST** /balances/usages | Create Balance Usage
[**create_payg_plan_price_item_service**](BalancesApi.md#create_payg_plan_price_item_service) | **POST** /balances/payg-plan-prices/{price_id}/items | Create Payg Plan Price Item
[**create_payg_plan_price_service**](BalancesApi.md#create_payg_plan_price_service) | **POST** /balances/payg-plans/{plan_id}/prices | Create Payg Plan Price
[**create_payg_plan_service**](BalancesApi.md#create_payg_plan_service) | **POST** /balances/payg-plans | Create Payg Plan
[**deactivate_payg_service**](BalancesApi.md#deactivate_payg_service) | **POST** /balances/items/{balance_id}/deactivate-payg | Deactivate Payg For Balance
[**delete_article_payg_activation_service**](BalancesApi.md#delete_article_payg_activation_service) | **DELETE** /balances/article-payg-activations/{activation_id} | Delete Article Payg Activation
[**delete_balance_type_service**](BalancesApi.md#delete_balance_type_service) | **DELETE** /balances/types/{balance_type_id} | Delete Balance Type
[**delete_balance_usage_category_service**](BalancesApi.md#delete_balance_usage_category_service) | **DELETE** /balances/usage-categories/{category_id} | Delete Balance Usage Category
[**delete_payg_plan_price_item_service**](BalancesApi.md#delete_payg_plan_price_item_service) | **DELETE** /balances/payg-plan-price-items/{item_id} | Delete Payg Plan Price Item
[**delete_payg_plan_price_service**](BalancesApi.md#delete_payg_plan_price_service) | **DELETE** /balances/payg-plan-prices/{price_id} | Delete Payg Plan Price
[**delete_payg_plan_service**](BalancesApi.md#delete_payg_plan_service) | **DELETE** /balances/payg-plans/{plan_id} | Delete Payg Plan
[**get_active_payg_activation_service**](BalancesApi.md#get_active_payg_activation_service) | **GET** /balances/items/{balance_id}/active-payg-activation | Get Active Payg Activation For Balance
[**get_article_payg_activation_service**](BalancesApi.md#get_article_payg_activation_service) | **GET** /balances/article-payg-activations/{activation_id} | Get Article Payg Activation By Id
[**get_article_payg_activations_service**](BalancesApi.md#get_article_payg_activations_service) | **GET** /balances/article-payg-activations | Get Article Payg Activations
[**get_balance_freeze_service**](BalancesApi.md#get_balance_freeze_service) | **GET** /balances/freezes/{freeze_id} | Get Balance Freeze By Id
[**get_balance_freezes_service**](BalancesApi.md#get_balance_freezes_service) | **GET** /balances/freezes | Get Balance Freezes
[**get_balance_service**](BalancesApi.md#get_balance_service) | **GET** /balances/items/{balance_id} | Get Balance By Id
[**get_balance_topup_logs_service**](BalancesApi.md#get_balance_topup_logs_service) | **GET** /balances/topup-logs | Get Balance Topup Logs
[**get_balance_type_service**](BalancesApi.md#get_balance_type_service) | **GET** /balances/types/{balance_type_id} | Get Balance Type By Id
[**get_balance_types_service**](BalancesApi.md#get_balance_types_service) | **GET** /balances/types | Get Balance Types
[**get_balance_usage_categories_service**](BalancesApi.md#get_balance_usage_categories_service) | **GET** /balances/usage-categories | Get Balance Usage Categories
[**get_balance_usage_category_service**](BalancesApi.md#get_balance_usage_category_service) | **GET** /balances/usage-categories/{category_id} | Get Balance Usage Category By Id
[**get_balance_usage_item_service**](BalancesApi.md#get_balance_usage_item_service) | **GET** /balances/usage-items/{item_id} | Get Balance Usage Item By Id
[**get_balance_usage_items_service**](BalancesApi.md#get_balance_usage_items_service) | **GET** /balances/usage-items | Get Balance Usage Items
[**get_balance_usage_service**](BalancesApi.md#get_balance_usage_service) | **GET** /balances/usages/{usage_id} | Get Balance Usage By Id
[**get_balance_usages_service**](BalancesApi.md#get_balance_usages_service) | **GET** /balances/usages | Get Balance Usages
[**get_balances_service**](BalancesApi.md#get_balances_service) | **GET** /balances/items | Get Balances
[**get_payg_activation_service**](BalancesApi.md#get_payg_activation_service) | **GET** /balances/payg-activations/{activation_id} | Get Payg Activation By Id
[**get_payg_activations_service**](BalancesApi.md#get_payg_activations_service) | **GET** /balances/payg-activations | Get Payg Activations
[**get_payg_plan_price_item_service**](BalancesApi.md#get_payg_plan_price_item_service) | **GET** /balances/payg-plan-price-items/{item_id} | Get Payg Plan Price Item By Id
[**get_payg_plan_price_items_service**](BalancesApi.md#get_payg_plan_price_items_service) | **GET** /balances/payg-plan-price-items | Get Payg Plan Price Items
[**get_payg_plan_price_payment_method_service**](BalancesApi.md#get_payg_plan_price_payment_method_service) | **GET** /balances/payg-plan-price-payment-methods/{entry_id} | Get Payg Plan Price Payment Method
[**get_payg_plan_price_service**](BalancesApi.md#get_payg_plan_price_service) | **GET** /balances/payg-plan-prices/{price_id} | Get Payg Plan Price By Id
[**get_payg_plan_prices_service**](BalancesApi.md#get_payg_plan_prices_service) | **GET** /balances/payg-plan-prices | Get Payg Plan Prices
[**get_payg_plan_service**](BalancesApi.md#get_payg_plan_service) | **GET** /balances/payg-plans/{plan_id} | Get Payg Plan By Id
[**get_payg_plans_service**](BalancesApi.md#get_payg_plans_service) | **GET** /balances/payg-plans | Get Payg Plans
[**list_payg_plan_price_payment_methods_service**](BalancesApi.md#list_payg_plan_price_payment_methods_service) | **GET** /balances/payg-plan-price-payment-methods | List Payg Plan Price Payment Methods
[**reserve_balance_usage_service**](BalancesApi.md#reserve_balance_usage_service) | **POST** /balances/usages/reserve | Reserve Balance Usage
[**set_balance_mandate_service**](BalancesApi.md#set_balance_mandate_service) | **PATCH** /balances/items/{balance_id}/mandate | Set Balance Mandate
[**update_balance_service**](BalancesApi.md#update_balance_service) | **PATCH** /balances/items/{balance_id} | Update Balance
[**update_balance_type_service**](BalancesApi.md#update_balance_type_service) | **PATCH** /balances/types/{balance_type_id} | Update Balance Type
[**update_balance_usage_category_service**](BalancesApi.md#update_balance_usage_category_service) | **PATCH** /balances/usage-categories/{category_id} | Update Balance Usage Category
[**update_payg_plan_price_item_service**](BalancesApi.md#update_payg_plan_price_item_service) | **PATCH** /balances/payg-plan-price-items/{item_id} | Update Payg Plan Price Item
[**update_payg_plan_price_service**](BalancesApi.md#update_payg_plan_price_service) | **PATCH** /balances/payg-plan-prices/{price_id} | Update Payg Plan Price
[**update_payg_plan_service**](BalancesApi.md#update_payg_plan_service) | **PATCH** /balances/payg-plans/{plan_id} | Update Payg Plan


# **activate_payg_service**
> PaygActivationPublic activate_payg_service(balance_id, payg_plan_id)

Activate Payg For Balance

Directly activate a PAYG plan for a balance. Only plans without an article binding are allowed here; article-bound plans are activated automatically via order completion.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.payg_activation_public import PaygActivationPublic
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    balance_id = 'balance_id_example' # str | 
    payg_plan_id = 'payg_plan_id_example' # str | ID of the PAYG plan to activate

    try:
        # Activate Payg For Balance
        api_response = api_instance.activate_payg_service(balance_id, payg_plan_id)
        print("The response of BalancesApi->activate_payg_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->activate_payg_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **balance_id** | **str**|  | 
 **payg_plan_id** | **str**| ID of the PAYG plan to activate | 

### Return type

[**PaygActivationPublic**](PaygActivationPublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cancel_reserved_balance_usage_service**
> BalanceUsagePublic cancel_reserved_balance_usage_service(usage_id)

Cancel Reserved Balance Usage

Cancel a reserved balance usage.

Cancelling a reservation refunds the reserved amount back to the balance.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.balance_usage_public import BalanceUsagePublic
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    usage_id = 'usage_id_example' # str | 

    try:
        # Cancel Reserved Balance Usage
        api_response = api_instance.cancel_reserved_balance_usage_service(usage_id)
        print("The response of BalancesApi->cancel_reserved_balance_usage_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->cancel_reserved_balance_usage_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **usage_id** | **str**|  | 

### Return type

[**BalanceUsagePublic**](BalanceUsagePublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **check_balance_isufficient_service**
> bool check_balance_isufficient_service(balance_id, total_cost)

Check Balance Is Sufficient

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    balance_id = 'balance_id_example' # str | ID of the balance to check
    total_cost = 3.4 # float | Total cost to check against the balance

    try:
        # Check Balance Is Sufficient
        api_response = api_instance.check_balance_isufficient_service(balance_id, total_cost)
        print("The response of BalancesApi->check_balance_isufficient_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->check_balance_isufficient_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **balance_id** | **str**| ID of the balance to check | 
 **total_cost** | **float**| Total cost to check against the balance | 

### Return type

**bool**

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **complete_reserved_balance_usage_service**
> BalanceUsagePublic complete_reserved_balance_usage_service(usage_id, balance_usage_reserve_complete_update)

Complete Reserved Balance Usage

Complete a reserved balance usage with actual usage items.

Completing a reservation requires items to be provided. The total_cost will be
calculated from the items and the difference to the reserved amount will be
refunded or charged.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.balance_usage_public import BalanceUsagePublic
from tiru_pay_service_api.models.balance_usage_reserve_complete_update import BalanceUsageReserveCompleteUpdate
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    usage_id = 'usage_id_example' # str | 
    balance_usage_reserve_complete_update = tiru_pay_service_api.BalanceUsageReserveCompleteUpdate() # BalanceUsageReserveCompleteUpdate | 

    try:
        # Complete Reserved Balance Usage
        api_response = api_instance.complete_reserved_balance_usage_service(usage_id, balance_usage_reserve_complete_update)
        print("The response of BalancesApi->complete_reserved_balance_usage_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->complete_reserved_balance_usage_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **usage_id** | **str**|  | 
 **balance_usage_reserve_complete_update** | [**BalanceUsageReserveCompleteUpdate**](BalanceUsageReserveCompleteUpdate.md)|  | 

### Return type

[**BalanceUsagePublic**](BalanceUsagePublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_article_payg_activation_service**
> ArticlePaygActivationPublic create_article_payg_activation_service(article_payg_activation_create)

Create Article Payg Activation

Bind a subscription article (or extension) to a PAYG plan. The article must have `is_subscription=true`.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.article_payg_activation_create import ArticlePaygActivationCreate
from tiru_pay_service_api.models.article_payg_activation_public import ArticlePaygActivationPublic
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    article_payg_activation_create = tiru_pay_service_api.ArticlePaygActivationCreate() # ArticlePaygActivationCreate | 

    try:
        # Create Article Payg Activation
        api_response = api_instance.create_article_payg_activation_service(article_payg_activation_create)
        print("The response of BalancesApi->create_article_payg_activation_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->create_article_payg_activation_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **article_payg_activation_create** | [**ArticlePaygActivationCreate**](ArticlePaygActivationCreate.md)|  | 

### Return type

[**ArticlePaygActivationPublic**](ArticlePaygActivationPublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_balance_service**
> BalancePublic create_balance_service(balance_create)

Create Balance

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.balance_create import BalanceCreate
from tiru_pay_service_api.models.balance_public import BalancePublic
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    balance_create = tiru_pay_service_api.BalanceCreate() # BalanceCreate | 

    try:
        # Create Balance
        api_response = api_instance.create_balance_service(balance_create)
        print("The response of BalancesApi->create_balance_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->create_balance_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **balance_create** | [**BalanceCreate**](BalanceCreate.md)|  | 

### Return type

[**BalancePublic**](BalancePublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_balance_type_service**
> BalanceTypePublic create_balance_type_service(balance_type_create)

Create Balance Type

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.balance_type_create import BalanceTypeCreate
from tiru_pay_service_api.models.balance_type_public import BalanceTypePublic
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    balance_type_create = tiru_pay_service_api.BalanceTypeCreate() # BalanceTypeCreate | 

    try:
        # Create Balance Type
        api_response = api_instance.create_balance_type_service(balance_type_create)
        print("The response of BalancesApi->create_balance_type_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->create_balance_type_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **balance_type_create** | [**BalanceTypeCreate**](BalanceTypeCreate.md)|  | 

### Return type

[**BalanceTypePublic**](BalanceTypePublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_balance_usage_category_service**
> BalanceUsageCategoryPublic create_balance_usage_category_service(balance_usage_category_create)

Create Balance Usage Category

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.balance_usage_category_create import BalanceUsageCategoryCreate
from tiru_pay_service_api.models.balance_usage_category_public import BalanceUsageCategoryPublic
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    balance_usage_category_create = tiru_pay_service_api.BalanceUsageCategoryCreate() # BalanceUsageCategoryCreate | 

    try:
        # Create Balance Usage Category
        api_response = api_instance.create_balance_usage_category_service(balance_usage_category_create)
        print("The response of BalancesApi->create_balance_usage_category_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->create_balance_usage_category_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **balance_usage_category_create** | [**BalanceUsageCategoryCreate**](BalanceUsageCategoryCreate.md)|  | 

### Return type

[**BalanceUsageCategoryPublic**](BalanceUsageCategoryPublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_balance_usage_service**
> BalanceUsagePublic create_balance_usage_service(balance_usage_create)

Create Balance Usage

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.balance_usage_create import BalanceUsageCreate
from tiru_pay_service_api.models.balance_usage_public import BalanceUsagePublic
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    balance_usage_create = tiru_pay_service_api.BalanceUsageCreate() # BalanceUsageCreate | 

    try:
        # Create Balance Usage
        api_response = api_instance.create_balance_usage_service(balance_usage_create)
        print("The response of BalancesApi->create_balance_usage_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->create_balance_usage_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **balance_usage_create** | [**BalanceUsageCreate**](BalanceUsageCreate.md)|  | 

### Return type

[**BalanceUsagePublic**](BalanceUsagePublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Successful Response |  -  |
**404** | Not found |  -  |
**402** | Insufficient balance |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_payg_plan_price_item_service**
> PaygPlanPriceItemPublic create_payg_plan_price_item_service(price_id, payg_plan_price_item_create)

Create Payg Plan Price Item

Add a per-category price item to a PaygPlanPrice.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.payg_plan_price_item_create import PaygPlanPriceItemCreate
from tiru_pay_service_api.models.payg_plan_price_item_public import PaygPlanPriceItemPublic
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    price_id = 'price_id_example' # str | 
    payg_plan_price_item_create = tiru_pay_service_api.PaygPlanPriceItemCreate() # PaygPlanPriceItemCreate | 

    try:
        # Create Payg Plan Price Item
        api_response = api_instance.create_payg_plan_price_item_service(price_id, payg_plan_price_item_create)
        print("The response of BalancesApi->create_payg_plan_price_item_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->create_payg_plan_price_item_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **price_id** | **str**|  | 
 **payg_plan_price_item_create** | [**PaygPlanPriceItemCreate**](PaygPlanPriceItemCreate.md)|  | 

### Return type

[**PaygPlanPriceItemPublic**](PaygPlanPriceItemPublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_payg_plan_price_service**
> PaygPlanPricePublic create_payg_plan_price_service(plan_id, payg_plan_price_create)

Create Payg Plan Price

Add a per-country price to a PAYG plan. Each plan may have at most one price per country.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.payg_plan_price_create import PaygPlanPriceCreate
from tiru_pay_service_api.models.payg_plan_price_public import PaygPlanPricePublic
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    plan_id = 'plan_id_example' # str | 
    payg_plan_price_create = tiru_pay_service_api.PaygPlanPriceCreate() # PaygPlanPriceCreate | 

    try:
        # Create Payg Plan Price
        api_response = api_instance.create_payg_plan_price_service(plan_id, payg_plan_price_create)
        print("The response of BalancesApi->create_payg_plan_price_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->create_payg_plan_price_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **plan_id** | **str**|  | 
 **payg_plan_price_create** | [**PaygPlanPriceCreate**](PaygPlanPriceCreate.md)|  | 

### Return type

[**PaygPlanPricePublic**](PaygPlanPricePublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_payg_plan_service**
> PaygPlanPublic create_payg_plan_service(payg_plan_create)

Create Payg Plan

Create a new PAYG plan for a balance type. Add per-country prices separately via POST /payg-plans/{plan_id}/prices.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.payg_plan_create import PaygPlanCreate
from tiru_pay_service_api.models.payg_plan_public import PaygPlanPublic
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    payg_plan_create = tiru_pay_service_api.PaygPlanCreate() # PaygPlanCreate | 

    try:
        # Create Payg Plan
        api_response = api_instance.create_payg_plan_service(payg_plan_create)
        print("The response of BalancesApi->create_payg_plan_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->create_payg_plan_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **payg_plan_create** | [**PaygPlanCreate**](PaygPlanCreate.md)|  | 

### Return type

[**PaygPlanPublic**](PaygPlanPublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deactivate_payg_service**
> deactivate_payg_service(balance_id)

Deactivate Payg For Balance

Deactivate the direct PAYG activation for a balance. Fails if the active activation was triggered by an article purchase.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    balance_id = 'balance_id_example' # str | 

    try:
        # Deactivate Payg For Balance
        api_instance.deactivate_payg_service(balance_id)
    except Exception as e:
        print("Exception when calling BalancesApi->deactivate_payg_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **balance_id** | **str**|  | 

### Return type

void (empty response body)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_article_payg_activation_service**
> delete_article_payg_activation_service(activation_id)

Delete Article Payg Activation

Hard-delete an article-to-PAYG-plan binding. Existing active PaygActivations are unaffected.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    activation_id = 'activation_id_example' # str | 

    try:
        # Delete Article Payg Activation
        api_instance.delete_article_payg_activation_service(activation_id)
    except Exception as e:
        print("Exception when calling BalancesApi->delete_article_payg_activation_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **activation_id** | **str**|  | 

### Return type

void (empty response body)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_balance_type_service**
> delete_balance_type_service(balance_type_id)

Delete Balance Type

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    balance_type_id = 'balance_type_id_example' # str | 

    try:
        # Delete Balance Type
        api_instance.delete_balance_type_service(balance_type_id)
    except Exception as e:
        print("Exception when calling BalancesApi->delete_balance_type_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **balance_type_id** | **str**|  | 

### Return type

void (empty response body)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_balance_usage_category_service**
> delete_balance_usage_category_service(category_id)

Delete Balance Usage Category

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    category_id = 'category_id_example' # str | 

    try:
        # Delete Balance Usage Category
        api_instance.delete_balance_usage_category_service(category_id)
    except Exception as e:
        print("Exception when calling BalancesApi->delete_balance_usage_category_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **category_id** | **str**|  | 

### Return type

void (empty response body)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_payg_plan_price_item_service**
> delete_payg_plan_price_item_service(item_id)

Delete Payg Plan Price Item

Hard-delete a PAYG plan price item.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    item_id = 'item_id_example' # str | 

    try:
        # Delete Payg Plan Price Item
        api_instance.delete_payg_plan_price_item_service(item_id)
    except Exception as e:
        print("Exception when calling BalancesApi->delete_payg_plan_price_item_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **item_id** | **str**|  | 

### Return type

void (empty response body)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_payg_plan_price_service**
> delete_payg_plan_price_service(price_id)

Delete Payg Plan Price

Hard-delete a PAYG plan price and all its items. Existing PaygActivation snapshots are unaffected.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    price_id = 'price_id_example' # str | 

    try:
        # Delete Payg Plan Price
        api_instance.delete_payg_plan_price_service(price_id)
    except Exception as e:
        print("Exception when calling BalancesApi->delete_payg_plan_price_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **price_id** | **str**|  | 

### Return type

void (empty response body)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_payg_plan_service**
> delete_payg_plan_service(plan_id)

Delete Payg Plan

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    plan_id = 'plan_id_example' # str | 

    try:
        # Delete Payg Plan
        api_instance.delete_payg_plan_service(plan_id)
    except Exception as e:
        print("Exception when calling BalancesApi->delete_payg_plan_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **plan_id** | **str**|  | 

### Return type

void (empty response body)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_active_payg_activation_service**
> PaygActivationPublic get_active_payg_activation_service(balance_id)

Get Active Payg Activation For Balance

Return the currently active PAYG activation for a balance, or 404 if none is active.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.payg_activation_public import PaygActivationPublic
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    balance_id = 'balance_id_example' # str | 

    try:
        # Get Active Payg Activation For Balance
        api_response = api_instance.get_active_payg_activation_service(balance_id)
        print("The response of BalancesApi->get_active_payg_activation_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->get_active_payg_activation_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **balance_id** | **str**|  | 

### Return type

[**PaygActivationPublic**](PaygActivationPublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_article_payg_activation_service**
> ArticlePaygActivationPublic get_article_payg_activation_service(activation_id)

Get Article Payg Activation By Id

Return a single article-to-PAYG-plan binding.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.article_payg_activation_public import ArticlePaygActivationPublic
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    activation_id = 'activation_id_example' # str | 

    try:
        # Get Article Payg Activation By Id
        api_response = api_instance.get_article_payg_activation_service(activation_id)
        print("The response of BalancesApi->get_article_payg_activation_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->get_article_payg_activation_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **activation_id** | **str**|  | 

### Return type

[**ArticlePaygActivationPublic**](ArticlePaygActivationPublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_article_payg_activations_service**
> PaginatedResultArticlePaygActivationPublic get_article_payg_activations_service(service_ids=service_ids, article_id=article_id, article_extension_id=article_extension_id, payg_plan_id=payg_plan_id, search=search, offset=offset, limit=limit)

Get Article Payg Activations

List article-to-PAYG-plan bindings. These determine which articles trigger automatic PAYG activation on purchase.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_article_payg_activation_public import PaginatedResultArticlePaygActivationPublic
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    service_ids = ['service_ids_example'] # List[str] |  (optional)
    article_id = 'article_id_example' # str |  (optional)
    article_extension_id = 'article_extension_id_example' # str |  (optional)
    payg_plan_id = 'payg_plan_id_example' # str |  (optional)
    search = 'search_example' # str |  (optional)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 100 # int | Pagination limit (optional) (default to 100)

    try:
        # Get Article Payg Activations
        api_response = api_instance.get_article_payg_activations_service(service_ids=service_ids, article_id=article_id, article_extension_id=article_extension_id, payg_plan_id=payg_plan_id, search=search, offset=offset, limit=limit)
        print("The response of BalancesApi->get_article_payg_activations_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->get_article_payg_activations_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_ids** | [**List[str]**](str.md)|  | [optional] 
 **article_id** | **str**|  | [optional] 
 **article_extension_id** | **str**|  | [optional] 
 **payg_plan_id** | **str**|  | [optional] 
 **search** | **str**|  | [optional] 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Pagination limit | [optional] [default to 100]

### Return type

[**PaginatedResultArticlePaygActivationPublic**](PaginatedResultArticlePaygActivationPublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_balance_freeze_service**
> BalanceFreezePublicLite get_balance_freeze_service(freeze_id)

Get Balance Freeze By Id

Get a single balance freeze by ID.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.balance_freeze_public_lite import BalanceFreezePublicLite
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    freeze_id = 'freeze_id_example' # str | 

    try:
        # Get Balance Freeze By Id
        api_response = api_instance.get_balance_freeze_service(freeze_id)
        print("The response of BalancesApi->get_balance_freeze_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->get_balance_freeze_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **freeze_id** | **str**|  | 

### Return type

[**BalanceFreezePublicLite**](BalanceFreezePublicLite.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_balance_freezes_service**
> PaginatedResultBalanceFreezePublic get_balance_freezes_service(service_ids=service_ids, customer_ids=customer_ids, balance_id=balance_id, freeze_status=freeze_status, created_by=created_by, offset=offset, limit=limit)

Get Balance Freezes

List balance freezes with optional filters.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_balance_freeze_public import PaginatedResultBalanceFreezePublic
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    service_ids = ['service_ids_example'] # List[str] |  (optional)
    customer_ids = ['customer_ids_example'] # List[str] |  (optional)
    balance_id = 'balance_id_example' # str |  (optional)
    freeze_status = tiru_pay_service_api.FreezeStatus() # FreezeStatus |  (optional)
    created_by = 'created_by_example' # str | Filter by creator user ID. Use empty string for system freezes. (optional)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 100 # int | Pagination limit (optional) (default to 100)

    try:
        # Get Balance Freezes
        api_response = api_instance.get_balance_freezes_service(service_ids=service_ids, customer_ids=customer_ids, balance_id=balance_id, freeze_status=freeze_status, created_by=created_by, offset=offset, limit=limit)
        print("The response of BalancesApi->get_balance_freezes_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->get_balance_freezes_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_ids** | [**List[str]**](str.md)|  | [optional] 
 **customer_ids** | [**List[str]**](str.md)|  | [optional] 
 **balance_id** | **str**|  | [optional] 
 **freeze_status** | [**FreezeStatus**](.md)|  | [optional] 
 **created_by** | **str**| Filter by creator user ID. Use empty string for system freezes. | [optional] 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Pagination limit | [optional] [default to 100]

### Return type

[**PaginatedResultBalanceFreezePublic**](PaginatedResultBalanceFreezePublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_balance_service**
> BalancePublic get_balance_service(balance_id)

Get Balance By Id

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.balance_public import BalancePublic
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    balance_id = 'balance_id_example' # str | 

    try:
        # Get Balance By Id
        api_response = api_instance.get_balance_service(balance_id)
        print("The response of BalancesApi->get_balance_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->get_balance_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **balance_id** | **str**|  | 

### Return type

[**BalancePublic**](BalancePublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_balance_topup_logs_service**
> PaginatedResultBalanceTopupLogPublic get_balance_topup_logs_service(balance_id=balance_id, order_position_id=order_position_id, topup_status=topup_status, search=search, offset=offset, limit=limit)

Get Balance Topup Logs

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_balance_topup_log_public import PaginatedResultBalanceTopupLogPublic
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    balance_id = 'balance_id_example' # str |  (optional)
    order_position_id = 'order_position_id_example' # str |  (optional)
    topup_status = tiru_pay_service_api.BalanceTopupStatus() # BalanceTopupStatus |  (optional)
    search = 'search_example' # str |  (optional)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 100 # int | Pagination limit (optional) (default to 100)

    try:
        # Get Balance Topup Logs
        api_response = api_instance.get_balance_topup_logs_service(balance_id=balance_id, order_position_id=order_position_id, topup_status=topup_status, search=search, offset=offset, limit=limit)
        print("The response of BalancesApi->get_balance_topup_logs_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->get_balance_topup_logs_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **balance_id** | **str**|  | [optional] 
 **order_position_id** | **str**|  | [optional] 
 **topup_status** | [**BalanceTopupStatus**](.md)|  | [optional] 
 **search** | **str**|  | [optional] 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Pagination limit | [optional] [default to 100]

### Return type

[**PaginatedResultBalanceTopupLogPublic**](PaginatedResultBalanceTopupLogPublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_balance_type_service**
> BalanceTypePublic get_balance_type_service(balance_type_id)

Get Balance Type By Id

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.balance_type_public import BalanceTypePublic
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    balance_type_id = 'balance_type_id_example' # str | 

    try:
        # Get Balance Type By Id
        api_response = api_instance.get_balance_type_service(balance_type_id)
        print("The response of BalancesApi->get_balance_type_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->get_balance_type_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **balance_type_id** | **str**|  | 

### Return type

[**BalanceTypePublic**](BalanceTypePublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_balance_types_service**
> PaginatedResultBalanceTypePublic get_balance_types_service(service_ids=service_ids, search=search, offset=offset, limit=limit)

Get Balance Types

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_balance_type_public import PaginatedResultBalanceTypePublic
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    service_ids = ['service_ids_example'] # List[str] |  (optional)
    search = 'search_example' # str | Search by id, name or description (optional)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 100 # int | Pagination limit (optional) (default to 100)

    try:
        # Get Balance Types
        api_response = api_instance.get_balance_types_service(service_ids=service_ids, search=search, offset=offset, limit=limit)
        print("The response of BalancesApi->get_balance_types_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->get_balance_types_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_ids** | [**List[str]**](str.md)|  | [optional] 
 **search** | **str**| Search by id, name or description | [optional] 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Pagination limit | [optional] [default to 100]

### Return type

[**PaginatedResultBalanceTypePublic**](PaginatedResultBalanceTypePublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_balance_usage_categories_service**
> PaginatedResultBalanceUsageCategoryPublic get_balance_usage_categories_service(service_ids=service_ids, balance_type_id=balance_type_id, offset=offset, limit=limit)

Get Balance Usage Categories

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_balance_usage_category_public import PaginatedResultBalanceUsageCategoryPublic
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    service_ids = ['service_ids_example'] # List[str] |  (optional)
    balance_type_id = 'balance_type_id_example' # str |  (optional)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 100 # int | Pagination limit (optional) (default to 100)

    try:
        # Get Balance Usage Categories
        api_response = api_instance.get_balance_usage_categories_service(service_ids=service_ids, balance_type_id=balance_type_id, offset=offset, limit=limit)
        print("The response of BalancesApi->get_balance_usage_categories_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->get_balance_usage_categories_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_ids** | [**List[str]**](str.md)|  | [optional] 
 **balance_type_id** | **str**|  | [optional] 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Pagination limit | [optional] [default to 100]

### Return type

[**PaginatedResultBalanceUsageCategoryPublic**](PaginatedResultBalanceUsageCategoryPublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_balance_usage_category_service**
> BalanceUsageCategoryPublic get_balance_usage_category_service(category_id)

Get Balance Usage Category By Id

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.balance_usage_category_public import BalanceUsageCategoryPublic
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    category_id = 'category_id_example' # str | 

    try:
        # Get Balance Usage Category By Id
        api_response = api_instance.get_balance_usage_category_service(category_id)
        print("The response of BalancesApi->get_balance_usage_category_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->get_balance_usage_category_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **category_id** | **str**|  | 

### Return type

[**BalanceUsageCategoryPublic**](BalanceUsageCategoryPublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_balance_usage_item_service**
> BalanceUsageItemPublic get_balance_usage_item_service(item_id)

Get Balance Usage Item By Id

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.balance_usage_item_public import BalanceUsageItemPublic
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    item_id = 'item_id_example' # str | 

    try:
        # Get Balance Usage Item By Id
        api_response = api_instance.get_balance_usage_item_service(item_id)
        print("The response of BalancesApi->get_balance_usage_item_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->get_balance_usage_item_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **item_id** | **str**|  | 

### Return type

[**BalanceUsageItemPublic**](BalanceUsageItemPublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_balance_usage_items_service**
> PaginatedResultBalanceUsageItemPublic get_balance_usage_items_service(service_ids=service_ids, usage_id=usage_id, category_id=category_id, offset=offset, limit=limit)

Get Balance Usage Items

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_balance_usage_item_public import PaginatedResultBalanceUsageItemPublic
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    service_ids = ['service_ids_example'] # List[str] |  (optional)
    usage_id = 'usage_id_example' # str |  (optional)
    category_id = 'category_id_example' # str |  (optional)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 100 # int | Pagination limit (optional) (default to 100)

    try:
        # Get Balance Usage Items
        api_response = api_instance.get_balance_usage_items_service(service_ids=service_ids, usage_id=usage_id, category_id=category_id, offset=offset, limit=limit)
        print("The response of BalancesApi->get_balance_usage_items_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->get_balance_usage_items_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_ids** | [**List[str]**](str.md)|  | [optional] 
 **usage_id** | **str**|  | [optional] 
 **category_id** | **str**|  | [optional] 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Pagination limit | [optional] [default to 100]

### Return type

[**PaginatedResultBalanceUsageItemPublic**](PaginatedResultBalanceUsageItemPublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_balance_usage_service**
> BalanceUsagePublic get_balance_usage_service(usage_id)

Get Balance Usage By Id

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.balance_usage_public import BalanceUsagePublic
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    usage_id = 'usage_id_example' # str | 

    try:
        # Get Balance Usage By Id
        api_response = api_instance.get_balance_usage_service(usage_id)
        print("The response of BalancesApi->get_balance_usage_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->get_balance_usage_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **usage_id** | **str**|  | 

### Return type

[**BalanceUsagePublic**](BalanceUsagePublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_balance_usages_service**
> PaginatedResultBalanceUsagePublic get_balance_usages_service(service_ids=service_ids, balance_id=balance_id, customer_id=customer_id, billing_status=billing_status, usage_item_category_ids=usage_item_category_ids, offset=offset, limit=limit)

Get Balance Usages

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_balance_usage_public import PaginatedResultBalanceUsagePublic
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    service_ids = ['service_ids_example'] # List[str] |  (optional)
    balance_id = 'balance_id_example' # str |  (optional)
    customer_id = 'customer_id_example' # str |  (optional)
    billing_status = tiru_pay_service_api.BalanceUsageStatus() # BalanceUsageStatus |  (optional)
    usage_item_category_ids = ['usage_item_category_ids_example'] # List[str] |  (optional)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 100 # int | Pagination limit (optional) (default to 100)

    try:
        # Get Balance Usages
        api_response = api_instance.get_balance_usages_service(service_ids=service_ids, balance_id=balance_id, customer_id=customer_id, billing_status=billing_status, usage_item_category_ids=usage_item_category_ids, offset=offset, limit=limit)
        print("The response of BalancesApi->get_balance_usages_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->get_balance_usages_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_ids** | [**List[str]**](str.md)|  | [optional] 
 **balance_id** | **str**|  | [optional] 
 **customer_id** | **str**|  | [optional] 
 **billing_status** | [**BalanceUsageStatus**](.md)|  | [optional] 
 **usage_item_category_ids** | [**List[str]**](str.md)|  | [optional] 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Pagination limit | [optional] [default to 100]

### Return type

[**PaginatedResultBalanceUsagePublic**](PaginatedResultBalanceUsagePublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_balances_service**
> PaginatedResultBalancePublic get_balances_service(service_ids=service_ids, customer_ids=customer_ids, balance_type_id=balance_type_id, offset=offset, limit=limit)

Get Balances

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_balance_public import PaginatedResultBalancePublic
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    service_ids = ['service_ids_example'] # List[str] |  (optional)
    customer_ids = ['customer_ids_example'] # List[str] |  (optional)
    balance_type_id = 'balance_type_id_example' # str |  (optional)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 100 # int | Pagination limit (optional) (default to 100)

    try:
        # Get Balances
        api_response = api_instance.get_balances_service(service_ids=service_ids, customer_ids=customer_ids, balance_type_id=balance_type_id, offset=offset, limit=limit)
        print("The response of BalancesApi->get_balances_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->get_balances_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_ids** | [**List[str]**](str.md)|  | [optional] 
 **customer_ids** | [**List[str]**](str.md)|  | [optional] 
 **balance_type_id** | **str**|  | [optional] 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Pagination limit | [optional] [default to 100]

### Return type

[**PaginatedResultBalancePublic**](PaginatedResultBalancePublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_payg_activation_service**
> PaygActivationPublic get_payg_activation_service(activation_id)

Get Payg Activation By Id

Return a single PAYG activation record.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.payg_activation_public import PaygActivationPublic
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    activation_id = 'activation_id_example' # str | 

    try:
        # Get Payg Activation By Id
        api_response = api_instance.get_payg_activation_service(activation_id)
        print("The response of BalancesApi->get_payg_activation_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->get_payg_activation_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **activation_id** | **str**|  | 

### Return type

[**PaygActivationPublic**](PaygActivationPublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_payg_activations_service**
> PaginatedResultPaygActivationPublic get_payg_activations_service(service_ids=service_ids, balance_id=balance_id, payg_plan_id=payg_plan_id, search=search, offset=offset, limit=limit)

Get Payg Activations

List PAYG activations (active and cancelled). Users must supply `balance_id` and can only see their own balances.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_payg_activation_public import PaginatedResultPaygActivationPublic
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    service_ids = ['service_ids_example'] # List[str] |  (optional)
    balance_id = 'balance_id_example' # str |  (optional)
    payg_plan_id = 'payg_plan_id_example' # str |  (optional)
    search = 'search_example' # str |  (optional)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 100 # int | Pagination limit (optional) (default to 100)

    try:
        # Get Payg Activations
        api_response = api_instance.get_payg_activations_service(service_ids=service_ids, balance_id=balance_id, payg_plan_id=payg_plan_id, search=search, offset=offset, limit=limit)
        print("The response of BalancesApi->get_payg_activations_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->get_payg_activations_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_ids** | [**List[str]**](str.md)|  | [optional] 
 **balance_id** | **str**|  | [optional] 
 **payg_plan_id** | **str**|  | [optional] 
 **search** | **str**|  | [optional] 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Pagination limit | [optional] [default to 100]

### Return type

[**PaginatedResultPaygActivationPublic**](PaginatedResultPaygActivationPublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_payg_plan_price_item_service**
> PaygPlanPriceItemPublic get_payg_plan_price_item_service(item_id)

Get Payg Plan Price Item By Id

Return a single PAYG plan price item.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.payg_plan_price_item_public import PaygPlanPriceItemPublic
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    item_id = 'item_id_example' # str | 

    try:
        # Get Payg Plan Price Item By Id
        api_response = api_instance.get_payg_plan_price_item_service(item_id)
        print("The response of BalancesApi->get_payg_plan_price_item_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->get_payg_plan_price_item_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **item_id** | **str**|  | 

### Return type

[**PaygPlanPriceItemPublic**](PaygPlanPriceItemPublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_payg_plan_price_items_service**
> PaginatedResultPaygPlanPriceItemPublic get_payg_plan_price_items_service(service_ids=service_ids, price_id=price_id, usage_category_id=usage_category_id, offset=offset, limit=limit)

Get Payg Plan Price Items

List per-category price items. Filter by `price_id` to get items for a specific PaygPlanPrice.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_payg_plan_price_item_public import PaginatedResultPaygPlanPriceItemPublic
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    service_ids = ['service_ids_example'] # List[str] |  (optional)
    price_id = 'price_id_example' # str |  (optional)
    usage_category_id = 'usage_category_id_example' # str |  (optional)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 100 # int | Pagination limit (optional) (default to 100)

    try:
        # Get Payg Plan Price Items
        api_response = api_instance.get_payg_plan_price_items_service(service_ids=service_ids, price_id=price_id, usage_category_id=usage_category_id, offset=offset, limit=limit)
        print("The response of BalancesApi->get_payg_plan_price_items_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->get_payg_plan_price_items_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_ids** | [**List[str]**](str.md)|  | [optional] 
 **price_id** | **str**|  | [optional] 
 **usage_category_id** | **str**|  | [optional] 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Pagination limit | [optional] [default to 100]

### Return type

[**PaginatedResultPaygPlanPriceItemPublic**](PaginatedResultPaygPlanPriceItemPublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_payg_plan_price_payment_method_service**
> PaygPlanPricePaymentMethodPublic get_payg_plan_price_payment_method_service(entry_id)

Get Payg Plan Price Payment Method

Get a single PaygPlanPricePaymentMethod by ID.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.payg_plan_price_payment_method_public import PaygPlanPricePaymentMethodPublic
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    entry_id = 'entry_id_example' # str | 

    try:
        # Get Payg Plan Price Payment Method
        api_response = api_instance.get_payg_plan_price_payment_method_service(entry_id)
        print("The response of BalancesApi->get_payg_plan_price_payment_method_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->get_payg_plan_price_payment_method_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **entry_id** | **str**|  | 

### Return type

[**PaygPlanPricePaymentMethodPublic**](PaygPlanPricePaymentMethodPublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_payg_plan_price_service**
> PaygPlanPricePublic get_payg_plan_price_service(price_id)

Get Payg Plan Price By Id

Return a single PAYG plan price entry.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.payg_plan_price_public import PaygPlanPricePublic
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    price_id = 'price_id_example' # str | 

    try:
        # Get Payg Plan Price By Id
        api_response = api_instance.get_payg_plan_price_service(price_id)
        print("The response of BalancesApi->get_payg_plan_price_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->get_payg_plan_price_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **price_id** | **str**|  | 

### Return type

[**PaygPlanPricePublic**](PaygPlanPricePublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_payg_plan_prices_service**
> PaginatedResultPaygPlanPricePublic get_payg_plan_prices_service(service_ids=service_ids, plan_ids=plan_ids, country_code=country_code, search=search, offset=offset, limit=limit)

Get Payg Plan Prices

List per-country price containers for PAYG plans.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_payg_plan_price_public import PaginatedResultPaygPlanPricePublic
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    service_ids = ['service_ids_example'] # List[str] |  (optional)
    plan_ids = ['plan_ids_example'] # List[str] |  (optional)
    country_code = 'country_code_example' # str |  (optional)
    search = 'search_example' # str |  (optional)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 100 # int | Pagination limit (optional) (default to 100)

    try:
        # Get Payg Plan Prices
        api_response = api_instance.get_payg_plan_prices_service(service_ids=service_ids, plan_ids=plan_ids, country_code=country_code, search=search, offset=offset, limit=limit)
        print("The response of BalancesApi->get_payg_plan_prices_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->get_payg_plan_prices_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_ids** | [**List[str]**](str.md)|  | [optional] 
 **plan_ids** | [**List[str]**](str.md)|  | [optional] 
 **country_code** | **str**|  | [optional] 
 **search** | **str**|  | [optional] 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Pagination limit | [optional] [default to 100]

### Return type

[**PaginatedResultPaygPlanPricePublic**](PaginatedResultPaygPlanPricePublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_payg_plan_service**
> PaygPlanPublic get_payg_plan_service(plan_id)

Get Payg Plan By Id

Return a single PAYG plan including its per-country prices.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.payg_plan_public import PaygPlanPublic
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    plan_id = 'plan_id_example' # str | 

    try:
        # Get Payg Plan By Id
        api_response = api_instance.get_payg_plan_service(plan_id)
        print("The response of BalancesApi->get_payg_plan_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->get_payg_plan_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **plan_id** | **str**|  | 

### Return type

[**PaygPlanPublic**](PaygPlanPublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_payg_plans_service**
> PaginatedResultPaygPlanPublicLite get_payg_plans_service(service_ids=service_ids, balance_type_id=balance_type_id, is_active=is_active, directly_activatable=directly_activatable, search=search, offset=offset, limit=limit)

Get Payg Plans

List PAYG plans. Use `directly_activatable=true` to return only plans activatable without an article purchase.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_payg_plan_public_lite import PaginatedResultPaygPlanPublicLite
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    service_ids = ['service_ids_example'] # List[str] |  (optional)
    balance_type_id = 'balance_type_id_example' # str |  (optional)
    is_active = True # bool |  (optional)
    directly_activatable = True # bool |  (optional)
    search = 'search_example' # str |  (optional)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 100 # int | Pagination limit (optional) (default to 100)

    try:
        # Get Payg Plans
        api_response = api_instance.get_payg_plans_service(service_ids=service_ids, balance_type_id=balance_type_id, is_active=is_active, directly_activatable=directly_activatable, search=search, offset=offset, limit=limit)
        print("The response of BalancesApi->get_payg_plans_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->get_payg_plans_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_ids** | [**List[str]**](str.md)|  | [optional] 
 **balance_type_id** | **str**|  | [optional] 
 **is_active** | **bool**|  | [optional] 
 **directly_activatable** | **bool**|  | [optional] 
 **search** | **str**|  | [optional] 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Pagination limit | [optional] [default to 100]

### Return type

[**PaginatedResultPaygPlanPublicLite**](PaginatedResultPaygPlanPublicLite.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_payg_plan_price_payment_methods_service**
> List[PaygPlanPricePaymentMethodPublic] list_payg_plan_price_payment_methods_service(payg_plan_price_id, customer_id=customer_id, is_enabled=is_enabled)

List Payg Plan Price Payment Methods

List payment methods allowed for a PAYG plan price.

If a user requests this endpoint, they can send a PaygPlan id instead of a PaygPlanPrice id, and the correct Plan will be fetched using the customer's country. (Note that you must send the customer_id then).

Args:
    session: Database session dependency.
    principal: The current authenticated user.
    scope_service_ids: List of service IDs the principal has access to.
    payg_plan_price_id: The ID of the PaygPlanPrice or PaygPlan
    customer_id: Optional customer ID to determine the country for fetching the correct PaygPlanPrice.
    is_enabled: Optional filter to return only enabled/disabled payment methods.
Returns:
    A list of PaygPlanPricePaymentMethodPublic objects.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.payg_plan_price_payment_method_public import PaygPlanPricePaymentMethodPublic
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    payg_plan_price_id = 'payg_plan_price_id_example' # str | 
    customer_id = 'customer_id_example' # str |  (optional)
    is_enabled = True # bool |  (optional)

    try:
        # List Payg Plan Price Payment Methods
        api_response = api_instance.list_payg_plan_price_payment_methods_service(payg_plan_price_id, customer_id=customer_id, is_enabled=is_enabled)
        print("The response of BalancesApi->list_payg_plan_price_payment_methods_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->list_payg_plan_price_payment_methods_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **payg_plan_price_id** | **str**|  | 
 **customer_id** | **str**|  | [optional] 
 **is_enabled** | **bool**|  | [optional] 

### Return type

[**List[PaygPlanPricePaymentMethodPublic]**](PaygPlanPricePaymentMethodPublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **reserve_balance_usage_service**
> BalanceUsagePublic reserve_balance_usage_service(balance_usage_reserve_create)

Reserve Balance Usage

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.balance_usage_public import BalanceUsagePublic
from tiru_pay_service_api.models.balance_usage_reserve_create import BalanceUsageReserveCreate
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    balance_usage_reserve_create = tiru_pay_service_api.BalanceUsageReserveCreate() # BalanceUsageReserveCreate | 

    try:
        # Reserve Balance Usage
        api_response = api_instance.reserve_balance_usage_service(balance_usage_reserve_create)
        print("The response of BalancesApi->reserve_balance_usage_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->reserve_balance_usage_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **balance_usage_reserve_create** | [**BalanceUsageReserveCreate**](BalanceUsageReserveCreate.md)|  | 

### Return type

[**BalanceUsagePublic**](BalanceUsagePublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Successful Response |  -  |
**404** | Not found |  -  |
**402** | Insufficient balance |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **set_balance_mandate_service**
> BalancePublic set_balance_mandate_service(balance_id, balance_update_mandate)

Set Balance Mandate

Link a mandate to a PAYG balance. Resolves any active MANDATE_REVOKED freeze.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.balance_public import BalancePublic
from tiru_pay_service_api.models.balance_update_mandate import BalanceUpdateMandate
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    balance_id = 'balance_id_example' # str | 
    balance_update_mandate = tiru_pay_service_api.BalanceUpdateMandate() # BalanceUpdateMandate | 

    try:
        # Set Balance Mandate
        api_response = api_instance.set_balance_mandate_service(balance_id, balance_update_mandate)
        print("The response of BalancesApi->set_balance_mandate_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->set_balance_mandate_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **balance_id** | **str**|  | 
 **balance_update_mandate** | [**BalanceUpdateMandate**](BalanceUpdateMandate.md)|  | 

### Return type

[**BalancePublic**](BalancePublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_balance_service**
> BalancePublic update_balance_service(balance_id, balance_update)

Update Balance

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.balance_public import BalancePublic
from tiru_pay_service_api.models.balance_update import BalanceUpdate
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    balance_id = 'balance_id_example' # str | 
    balance_update = tiru_pay_service_api.BalanceUpdate() # BalanceUpdate | 

    try:
        # Update Balance
        api_response = api_instance.update_balance_service(balance_id, balance_update)
        print("The response of BalancesApi->update_balance_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->update_balance_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **balance_id** | **str**|  | 
 **balance_update** | [**BalanceUpdate**](BalanceUpdate.md)|  | 

### Return type

[**BalancePublic**](BalancePublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_balance_type_service**
> BalanceTypePublic update_balance_type_service(balance_type_id, balance_type_update)

Update Balance Type

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.balance_type_public import BalanceTypePublic
from tiru_pay_service_api.models.balance_type_update import BalanceTypeUpdate
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    balance_type_id = 'balance_type_id_example' # str | 
    balance_type_update = tiru_pay_service_api.BalanceTypeUpdate() # BalanceTypeUpdate | 

    try:
        # Update Balance Type
        api_response = api_instance.update_balance_type_service(balance_type_id, balance_type_update)
        print("The response of BalancesApi->update_balance_type_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->update_balance_type_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **balance_type_id** | **str**|  | 
 **balance_type_update** | [**BalanceTypeUpdate**](BalanceTypeUpdate.md)|  | 

### Return type

[**BalanceTypePublic**](BalanceTypePublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_balance_usage_category_service**
> BalanceUsageCategoryPublic update_balance_usage_category_service(category_id, balance_usage_category_update)

Update Balance Usage Category

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.balance_usage_category_public import BalanceUsageCategoryPublic
from tiru_pay_service_api.models.balance_usage_category_update import BalanceUsageCategoryUpdate
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    category_id = 'category_id_example' # str | 
    balance_usage_category_update = tiru_pay_service_api.BalanceUsageCategoryUpdate() # BalanceUsageCategoryUpdate | 

    try:
        # Update Balance Usage Category
        api_response = api_instance.update_balance_usage_category_service(category_id, balance_usage_category_update)
        print("The response of BalancesApi->update_balance_usage_category_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->update_balance_usage_category_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **category_id** | **str**|  | 
 **balance_usage_category_update** | [**BalanceUsageCategoryUpdate**](BalanceUsageCategoryUpdate.md)|  | 

### Return type

[**BalanceUsageCategoryPublic**](BalanceUsageCategoryPublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_payg_plan_price_item_service**
> PaygPlanPriceItemPublic update_payg_plan_price_item_service(item_id, payg_plan_price_item_update)

Update Payg Plan Price Item

Update an existing PAYG plan price item.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.payg_plan_price_item_public import PaygPlanPriceItemPublic
from tiru_pay_service_api.models.payg_plan_price_item_update import PaygPlanPriceItemUpdate
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    item_id = 'item_id_example' # str | 
    payg_plan_price_item_update = tiru_pay_service_api.PaygPlanPriceItemUpdate() # PaygPlanPriceItemUpdate | 

    try:
        # Update Payg Plan Price Item
        api_response = api_instance.update_payg_plan_price_item_service(item_id, payg_plan_price_item_update)
        print("The response of BalancesApi->update_payg_plan_price_item_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->update_payg_plan_price_item_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **item_id** | **str**|  | 
 **payg_plan_price_item_update** | [**PaygPlanPriceItemUpdate**](PaygPlanPriceItemUpdate.md)|  | 

### Return type

[**PaygPlanPriceItemPublic**](PaygPlanPriceItemPublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_payg_plan_price_service**
> PaygPlanPricePublic update_payg_plan_price_service(price_id, payg_plan_price_update)

Update Payg Plan Price

Update the price_per_unit of an existing PAYG plan price.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.payg_plan_price_public import PaygPlanPricePublic
from tiru_pay_service_api.models.payg_plan_price_update import PaygPlanPriceUpdate
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    price_id = 'price_id_example' # str | 
    payg_plan_price_update = tiru_pay_service_api.PaygPlanPriceUpdate() # PaygPlanPriceUpdate | 

    try:
        # Update Payg Plan Price
        api_response = api_instance.update_payg_plan_price_service(price_id, payg_plan_price_update)
        print("The response of BalancesApi->update_payg_plan_price_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->update_payg_plan_price_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **price_id** | **str**|  | 
 **payg_plan_price_update** | [**PaygPlanPriceUpdate**](PaygPlanPriceUpdate.md)|  | 

### Return type

[**PaygPlanPricePublic**](PaygPlanPricePublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_payg_plan_service**
> PaygPlanPublic update_payg_plan_service(plan_id, payg_plan_update)

Update Payg Plan

Update a PAYG plan. Set `is_active=false` to deactivate it (soft-delete).

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.payg_plan_public import PaygPlanPublic
from tiru_pay_service_api.models.payg_plan_update import PaygPlanUpdate
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.BalancesApi(api_client)
    plan_id = 'plan_id_example' # str | 
    payg_plan_update = tiru_pay_service_api.PaygPlanUpdate() # PaygPlanUpdate | 

    try:
        # Update Payg Plan
        api_response = api_instance.update_payg_plan_service(plan_id, payg_plan_update)
        print("The response of BalancesApi->update_payg_plan_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BalancesApi->update_payg_plan_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **plan_id** | **str**|  | 
 **payg_plan_update** | [**PaygPlanUpdate**](PaygPlanUpdate.md)|  | 

### Return type

[**PaygPlanPublic**](PaygPlanPublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


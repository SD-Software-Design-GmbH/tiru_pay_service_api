# tiru_pay_service_api.ReferralsApi

All URIs are relative to *http://host.docker.internal:8100/service*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_referral_policy_service**](ReferralsApi.md#create_referral_policy_service) | **POST** /referrals/policy | Create Referral Policy
[**get_customer_service_code_service**](ReferralsApi.md#get_customer_service_code_service) | **GET** /referrals/customer-code | Get My Referral Code
[**get_referral_policy_service**](ReferralsApi.md#get_referral_policy_service) | **GET** /referrals/policy | Get Referral Policy
[**list_referral_payouts_service**](ReferralsApi.md#list_referral_payouts_service) | **GET** /referrals/payouts | List Referral Payouts
[**list_referral_redemptions_service**](ReferralsApi.md#list_referral_redemptions_service) | **GET** /referrals/redemptions | List Referral Redemptions
[**update_referral_policy_service**](ReferralsApi.md#update_referral_policy_service) | **PATCH** /referrals/policy | Update Referral Policy


# **create_referral_policy_service**
> ReferralPolicyPublic create_referral_policy_service(service_id, referral_policy_create)

Create Referral Policy

Create a service's referral policy, with its initial tier ladder if `tiers` is provided.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.referral_policy_create import ReferralPolicyCreate
from tiru_pay_service_api.models.referral_policy_public import ReferralPolicyPublic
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
    api_instance = tiru_pay_service_api.ReferralsApi(api_client)
    service_id = 'service_id_example' # str | 
    referral_policy_create = tiru_pay_service_api.ReferralPolicyCreate() # ReferralPolicyCreate | 

    try:
        # Create Referral Policy
        api_response = api_instance.create_referral_policy_service(service_id, referral_policy_create)
        print("The response of ReferralsApi->create_referral_policy_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ReferralsApi->create_referral_policy_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_id** | **str**|  | 
 **referral_policy_create** | [**ReferralPolicyCreate**](ReferralPolicyCreate.md)|  | 

### Return type

[**ReferralPolicyPublic**](ReferralPolicyPublic.md)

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

# **get_customer_service_code_service**
> ReferralCodePublic get_customer_service_code_service(customer_id)

Get My Referral Code

Get or lazily create the calling user's referral code for one of their customers.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.referral_code_public import ReferralCodePublic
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
    api_instance = tiru_pay_service_api.ReferralsApi(api_client)
    customer_id = 'customer_id_example' # str | 

    try:
        # Get My Referral Code
        api_response = api_instance.get_customer_service_code_service(customer_id)
        print("The response of ReferralsApi->get_customer_service_code_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ReferralsApi->get_customer_service_code_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_id** | **str**|  | 

### Return type

[**ReferralCodePublic**](ReferralCodePublic.md)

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

# **get_referral_policy_service**
> ReferralPolicyPublic get_referral_policy_service(service_id)

Get Referral Policy

Fetch a service's referral policy, including its reward tiers.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.referral_policy_public import ReferralPolicyPublic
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
    api_instance = tiru_pay_service_api.ReferralsApi(api_client)
    service_id = 'service_id_example' # str | 

    try:
        # Get Referral Policy
        api_response = api_instance.get_referral_policy_service(service_id)
        print("The response of ReferralsApi->get_referral_policy_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ReferralsApi->get_referral_policy_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_id** | **str**|  | 

### Return type

[**ReferralPolicyPublic**](ReferralPolicyPublic.md)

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

# **list_referral_payouts_service**
> PaginatedResultReferralPayoutPublic list_referral_payouts_service(service_ids=service_ids, offset=offset, limit=limit)

List Referral Payouts

Operations-scoped view of the full referral payout ledger (all statuses,
all customers) for reconciliation.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_referral_payout_public import PaginatedResultReferralPayoutPublic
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
    api_instance = tiru_pay_service_api.ReferralsApi(api_client)
    service_ids = ['service_ids_example'] # List[str] |  (optional)
    offset = 0 # int |  (optional) (default to 0)
    limit = 100 # int |  (optional) (default to 100)

    try:
        # List Referral Payouts
        api_response = api_instance.list_referral_payouts_service(service_ids=service_ids, offset=offset, limit=limit)
        print("The response of ReferralsApi->list_referral_payouts_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ReferralsApi->list_referral_payouts_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_ids** | [**List[str]**](str.md)|  | [optional] 
 **offset** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] [default to 100]

### Return type

[**PaginatedResultReferralPayoutPublic**](PaginatedResultReferralPayoutPublic.md)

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

# **list_referral_redemptions_service**
> PaginatedResultReferralRewardProgressPublic list_referral_redemptions_service(service_ids=service_ids, offset=offset, limit=limit)

List Referral Redemptions

List all referral redemptions for the caller's services.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_referral_reward_progress_public import PaginatedResultReferralRewardProgressPublic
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
    api_instance = tiru_pay_service_api.ReferralsApi(api_client)
    service_ids = ['service_ids_example'] # List[str] |  (optional)
    offset = 0 # int |  (optional) (default to 0)
    limit = 100 # int |  (optional) (default to 100)

    try:
        # List Referral Redemptions
        api_response = api_instance.list_referral_redemptions_service(service_ids=service_ids, offset=offset, limit=limit)
        print("The response of ReferralsApi->list_referral_redemptions_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ReferralsApi->list_referral_redemptions_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_ids** | [**List[str]**](str.md)|  | [optional] 
 **offset** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] [default to 100]

### Return type

[**PaginatedResultReferralRewardProgressPublic**](PaginatedResultReferralRewardProgressPublic.md)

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

# **update_referral_policy_service**
> ReferralPolicyPublic update_referral_policy_service(service_id, referral_policy_update)

Update Referral Policy

Update a service's existing referral policy, replacing its tier ladder
atomically if `tiers` is provided.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.referral_policy_public import ReferralPolicyPublic
from tiru_pay_service_api.models.referral_policy_update import ReferralPolicyUpdate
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
    api_instance = tiru_pay_service_api.ReferralsApi(api_client)
    service_id = 'service_id_example' # str | 
    referral_policy_update = tiru_pay_service_api.ReferralPolicyUpdate() # ReferralPolicyUpdate | 

    try:
        # Update Referral Policy
        api_response = api_instance.update_referral_policy_service(service_id, referral_policy_update)
        print("The response of ReferralsApi->update_referral_policy_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ReferralsApi->update_referral_policy_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_id** | **str**|  | 
 **referral_policy_update** | [**ReferralPolicyUpdate**](ReferralPolicyUpdate.md)|  | 

### Return type

[**ReferralPolicyPublic**](ReferralPolicyPublic.md)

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


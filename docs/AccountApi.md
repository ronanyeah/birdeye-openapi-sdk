# \AccountApi

All URIs are relative to *https://public-api.birdeye.so*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_blockchain_v1_account_detail**](AccountApi.md#get_blockchain_v1_account_detail) | **GET** /blockchain/v1/account/detail | Blockchain - Account Detail
[**get_blockchain_v1_account_token_accounts**](AccountApi.md#get_blockchain_v1_account_token_accounts) | **GET** /blockchain/v1/account/token-accounts | Blockchain - Token Accounts
[**post_blockchain_v1_account_detail_multiple**](AccountApi.md#post_blockchain_v1_account_detail_multiple) | **POST** /blockchain/v1/account/detail/multiple | Blockchain - Multiple Account Details



## get_blockchain_v1_account_detail

> models::BlockchainAccountDetailResponse get_blockchain_v1_account_detail(address)
Blockchain - Account Detail

Returns account details for a Solana address. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**address** | **String** | Solana account address. | [required] |

### Return type

[**models::BlockchainAccountDetailResponse**](BlockchainAccountDetailResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_blockchain_v1_account_token_accounts

> models::BlockchainTokenAccountsResponse get_blockchain_v1_account_token_accounts(owner, state, hide_zero)
Blockchain - Token Accounts

Returns token accounts owned by a Solana address. Omit state to return all states. hide_zero defaults to false. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**owner** | **String** | Solana owner address. | [required] |
**state** | Option<**String**> | Filter by state. Omit to return all states. |  |
**hide_zero** | Option<**bool**> | Exclude token accounts with zero balance. Defaults to false. |  |[default to false]

### Return type

[**models::BlockchainTokenAccountsResponse**](BlockchainTokenAccountsResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## post_blockchain_v1_account_detail_multiple

> models::BlockchainAccountMultipleResponse post_blockchain_v1_account_detail_multiple(post_blockchain_v1_account_detail_multiple_request)
Blockchain - Multiple Account Details

Returns account details for up to 100 Solana addresses. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**post_blockchain_v1_account_detail_multiple_request** | [**PostBlockchainV1AccountDetailMultipleRequest**](PostBlockchainV1AccountDetailMultipleRequest.md) |  | [required] |

### Return type

[**models::BlockchainAccountMultipleResponse**](BlockchainAccountMultipleResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


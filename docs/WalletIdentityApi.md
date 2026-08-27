# \WalletIdentityApi

All URIs are relative to *https://public-api.birdeye.so*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_identity_v1_domains**](WalletIdentityApi.md#get_identity_v1_domains) | **GET** /identity/v1/domains | Wallet Identity - Domains
[**get_identity_v1_single**](WalletIdentityApi.md#get_identity_v1_single) | **GET** /identity/v1/single | Wallet Identity - Single
[**post_identity_v1_multiple**](WalletIdentityApi.md#post_identity_v1_multiple) | **POST** /identity/v1/multiple | Wallet Identity - Multiple



## get_identity_v1_domains

> models::IdentityDomainsResponse get_identity_v1_domains(address, offset, limit)
Wallet Identity - Domains

The full, paginated .sol domain list for one wallet (a wallet can own 100k+). Domains are ordered shortest-first then alphabetical, so page 1 matches the domains preview from the single/multiple endpoints. Only wallets return domains. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**address** | **String** | The wallet address to list .sol domains for. | [required] |
**offset** | Option<**i32**> | Number of domains to skip. Defaults to 0. |  |[default to 0]
**limit** | Option<**i32**> | Page size. Defaults to 50, maximum 100. |  |[default to 50]

### Return type

[**models::IdentityDomainsResponse**](IdentityDomainsResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_identity_v1_single

> models::IdentitySingleResponse get_identity_v1_single(address)
Wallet Identity - Single

Resolve one address to a compact identity: its type, named entity, display label, category, tags, and — for wallets — the .sol domains it owns (a preview capped at 20, with `domains_total` for the true count). A .sol domain passed as `address` resolves to its owner. Non-wallet identities do not return domains. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**address** | **String** | A Solana wallet address, or a .sol domain that resolves to its owner. | [required] |

### Return type

[**models::IdentitySingleResponse**](IdentitySingleResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## post_identity_v1_multiple

> models::IdentityMultipleResponse post_identity_v1_multiple(post_blockchain_v1_account_detail_multiple_request)
Wallet Identity - Multiple

Resolve up to 100 addresses to their identities in one request. Returns a map keyed by address; each value has the same shape as the single endpoint. Addresses with no identity are omitted. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**post_blockchain_v1_account_detail_multiple_request** | [**PostBlockchainV1AccountDetailMultipleRequest**](PostBlockchainV1AccountDetailMultipleRequest.md) |  | [required] |

### Return type

[**models::IdentityMultipleResponse**](IdentityMultipleResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


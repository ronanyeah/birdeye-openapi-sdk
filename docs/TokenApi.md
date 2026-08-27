# \TokenApi

All URIs are relative to *https://public-api.birdeye.so*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_blockchain_v1_token_metadata**](TokenApi.md#get_blockchain_v1_token_metadata) | **GET** /blockchain/v1/token/metadata | Blockchain - Token Metadata
[**post_blockchain_v1_token_metadata_multiple**](TokenApi.md#post_blockchain_v1_token_metadata_multiple) | **POST** /blockchain/v1/token/metadata/multiple | Blockchain - Multiple Token Metadata



## get_blockchain_v1_token_metadata

> models::BlockchainTokenMetadataResponse get_blockchain_v1_token_metadata(token)
Blockchain - Token Metadata

Returns metadata for a Solana token mint. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**token** | **String** | Solana token mint address. | [required] |

### Return type

[**models::BlockchainTokenMetadataResponse**](BlockchainTokenMetadataResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## post_blockchain_v1_token_metadata_multiple

> models::BlockchainTokenMetadataMultipleResponse post_blockchain_v1_token_metadata_multiple(post_blockchain_v1_token_metadata_multiple_request)
Blockchain - Multiple Token Metadata

Returns metadata for up to 100 Solana token mints. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**post_blockchain_v1_token_metadata_multiple_request** | [**PostBlockchainV1TokenMetadataMultipleRequest**](PostBlockchainV1TokenMetadataMultipleRequest.md) |  | [required] |

### Return type

[**models::BlockchainTokenMetadataMultipleResponse**](BlockchainTokenMetadataMultipleResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


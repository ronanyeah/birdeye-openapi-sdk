# \TransactionApi

All URIs are relative to *https://public-api.birdeye.so*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_blockchain_v1_transaction_detail**](TransactionApi.md#get_blockchain_v1_transaction_detail) | **GET** /blockchain/v1/transaction/detail | Blockchain - Transaction Detail



## get_blockchain_v1_transaction_detail

> models::BlockchainTransactionDetailResponse get_blockchain_v1_transaction_detail(signature)
Blockchain - Transaction Detail

Returns details for a Solana transaction signature. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**signature** | **String** | Solana transaction signature. | [required] |

### Return type

[**models::BlockchainTransactionDetailResponse**](BlockchainTransactionDetailResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


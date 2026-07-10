# \BlockchainApi

All URIs are relative to *https://public-api.birdeye.so*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_defi_networks**](BlockchainApi.md#get_defi_networks) | **GET** /defi/networks | Supported Networks
[**get_defi_v3_txs_latest_block**](BlockchainApi.md#get_defi_v3_txs_latest_block) | **GET** /defi/v3/txs/latest-block | Trades - Latest Block Number



## get_defi_networks

> models::SupportedNetworksResponse get_defi_networks()
Supported Networks

Retrieve a list of all supported networks.

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::SupportedNetworksResponse**](SupportedNetworksResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_defi_v3_txs_latest_block

> models::DefiTxsV3LatestBlockResponse get_defi_v3_txs_latest_block(x_chain)
Trades - Latest Block Number

Retrieve the latest block number of trades on a chain

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**x_chain** | Option<**String**> | A chain name listed in supported networks. |  |[default to solana]

### Return type

[**models::DefiTxsV3LatestBlockResponse**](DefiTxsV3LatestBlockResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


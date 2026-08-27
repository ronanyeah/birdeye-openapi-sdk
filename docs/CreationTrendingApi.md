# \CreationTrendingApi

All URIs are relative to *https://public-api.birdeye.so*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_defi_token_creation_info**](CreationTrendingApi.md#get_defi_token_creation_info) | **GET** /defi/token_creation_info | Token - Creation Token Info
[**get_defi_token_trending**](CreationTrendingApi.md#get_defi_token_trending) | **GET** /defi/token_trending | Token - Trending List



## get_defi_token_creation_info

> models::DefiTokenCreationInfoResponse get_defi_token_creation_info(address, x_chain)
Token - Creation Token Info

Retrieve the creation transaction information of a specified token

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**address** | **String** | The address of the token contract. | [required] |
**x_chain** | Option<**String**> | Solana, BSC, Base, Ethereum, Monad, Robinhood networks only. |  |[default to solana]

### Return type

[**models::DefiTokenCreationInfoResponse**](DefiTokenCreationInfoResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_defi_token_trending

> models::DefiTokenTrendingListResponse get_defi_token_trending(sort_by, sort_type, x_chain, interval, offset, limit, ui_amount_mode)
Token - Trending List

Retrieve a dynamic and up-to-date list of trending tokens based on specified sorting criteria.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**sort_by** | **String** | Specify the sort field. | [required] |[default to rank]
**sort_type** | **String** | Specify the sort order. | [required] |[default to asc]
**x_chain** | Option<**String**> | A chain name listed in supported networks. |  |[default to solana]
**interval** | Option<**String**> | Specify the interval of trending. |  |[default to 24h]
**offset** | Option<**i32**> | Specify the offset for pagination. Filter for records with offset greater than the specified offset value, including those with offset equal to the specified offset. |  |[default to 0]
**limit** | Option<**i32**> | Number of items per page. |  |[default to 50]
**ui_amount_mode** | Option<**String**> | Indicate whether to use the scaled amount for scaled ui amount tokens. Only support solana |  |[default to scaled]

### Return type

[**models::DefiTokenTrendingListResponse**](DefiTokenTrendingListResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


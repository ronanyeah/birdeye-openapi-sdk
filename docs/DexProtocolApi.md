# \DexProtocolApi

All URIs are relative to *https://public-api.birdeye.so*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_market_v1_blockchain_metrics**](DexProtocolApi.md#get_market_v1_blockchain_metrics) | **GET** /market/v1/blockchain-metrics | Blockchain Market Metrics



## get_market_v1_blockchain_metrics

> models::MarketHistoryResponseType get_market_v1_blockchain_metrics(x_chain, time_frame, time, direction, count)
Blockchain Market Metrics

Retrieves market metrics for the specified blockchain, aggregated by the specified time frame. The response includes trading metrics (trading volume, trade count, and active trading tokens) aggregated over each time frame, and snapshot metric (stablecoin market capitalization) representing values at the end of each time frame.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**x_chain** | Option<**String**> | Solana network only. |  |[default to solana]
**time_frame** | Option<**String**> | The aggregation interval for the returned data. |  |[default to 1D]
**time** | Option<**i32**> | The reference unix timestamp in seconds to start retrieving data. Defaults to the current time. |  |
**direction** | Option<**String**> | The retrieval direction relative to the reference time. |  |[default to backward]
**count** | Option<**i32**> | Limit the number of data records returned. |  |[default to 10]

### Return type

[**models::MarketHistoryResponseType**](MarketHistoryResponseType.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


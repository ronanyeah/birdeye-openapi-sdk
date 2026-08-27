# \SmartMoneyApi

All URIs are relative to *https://public-api.birdeye.so*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_smart_money_v1_token_list**](SmartMoneyApi.md#get_smart_money_v1_token_list) | **GET** /smart-money/v1/token/list | Smart Money - Token List



## get_smart_money_v1_token_list

> models::SmartMoneyTokenListResponse get_smart_money_v1_token_list(x_chain, interval, trader_style, sort_by, sort_type, offset, limit)
Smart Money - Token List

Returns tokens identified via smart money traders, segmented by trader style and risk appetite.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**x_chain** | Option<**String**> | The chain support PNL data. |  |[default to solana]
**interval** | Option<**String**> |  |  |[default to 1d]
**trader_style** | Option<**String**> |  |  |[default to all]
**sort_by** | Option<**String**> |  |  |[default to smart_traders_no]
**sort_type** | Option<**String**> | Specify the sort order. |  |[default to desc]
**offset** | Option<**i32**> | Pagination start position. offset + limit <= 10000 |  |[default to 0]
**limit** | Option<**i32**> |  |  |[default to 20]

### Return type

[**models::SmartMoneyTokenListResponse**](SmartMoneyTokenListResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


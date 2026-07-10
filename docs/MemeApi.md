# \MemeApi

All URIs are relative to *https://public-api.birdeye.so*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_defi_v3_token_meme_detail_single**](MemeApi.md#get_defi_v3_token_meme_detail_single) | **GET** /defi/v3/token/meme/detail/single | Meme Token Detail - Single
[**get_defi_v3_token_meme_list**](MemeApi.md#get_defi_v3_token_meme_list) | **GET** /defi/v3/token/meme/list | Meme Token - List



## get_defi_v3_token_meme_detail_single

> models::CommonResponseType get_defi_v3_token_meme_detail_single(address, x_chain)
Meme Token Detail - Single

Get detail of given meme token

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**address** | **String** | Address of a meme token | [required] |[default to HHuLN58RAJoyNxwYte8NdEyV7dhQzDCLXDmTraHspump]
**x_chain** | Option<**String**> | Meme networks support. |  |[default to solana]

### Return type

[**models::CommonResponseType**](CommonResponseType.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_defi_v3_token_meme_list

> models::TraversableArrayOfObjectResponseType get_defi_v3_token_meme_list(sort_by, sort_type, x_chain, source, creator, platform_id, graduated, min_progress_percent, max_progress_percent, min_graduated_time, max_graduated_time, min_creation_time, max_creation_time, min_liquidity, max_liquidity, min_market_cap, max_market_cap, min_fdv, max_fdv, min_recent_listing_time, max_recent_listing_time, min_last_trade_unix_time, max_last_trade_unix_time, min_holder, min_volume_1m_usd, min_volume_5m_usd, min_volume_30m_usd, min_volume_1h_usd, min_volume_2h_usd, min_volume_4h_usd, min_volume_8h_usd, min_volume_24h_usd, min_volume_7d_usd, min_volume_30d_usd, min_volume_1m_change_percent, min_volume_5m_change_percent, min_volume_30m_change_percent, min_volume_1h_change_percent, min_volume_2h_change_percent, min_volume_4h_change_percent, min_volume_8h_change_percent, min_volume_24h_change_percent, min_volume_7d_change_percent, min_volume_30d_change_percent, min_price_change_1m_percent, min_price_change_5m_percent, min_price_change_30m_percent, min_price_change_1h_percent, min_price_change_2h_percent, min_price_change_4h_percent, min_price_change_8h_percent, min_price_change_24h_percent, min_price_change_7d_percent, min_price_change_30d_percent, min_trade_1m_count, min_trade_5m_count, min_trade_30m_count, min_trade_1h_count, min_trade_2h_count, min_trade_4h_count, min_trade_8h_count, min_trade_24h_count, min_trade_7d_count, min_trade_30d_count, min_global_fees_paid, offset, limit)
Meme Token - List

Get list of meme tokens

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**sort_by** | **String** |  | [required] |[default to progress_percent]
**sort_type** | **String** | Specify the sort order. | [required] |[default to desc]
**x_chain** | Option<**String**> | Meme networks support. |  |[default to solana]
**source** | Option<**String**> | Source name of the meme token. Default to all |  |[default to all]
**creator** | Option<**String**> | Creator of the meme token |  |
**platform_id** | Option<**String**> | The program address of the meme platform. |  |
**graduated** | Option<**bool**> | Filter meme tokens which already graduated |  |
**min_progress_percent** | Option<**f64**> |  |  |
**max_progress_percent** | Option<**f64**> |  |  |
**min_graduated_time** | Option<**f64**> |  |  |
**max_graduated_time** | Option<**f64**> |  |  |
**min_creation_time** | Option<**f64**> |  |  |
**max_creation_time** | Option<**f64**> |  |  |
**min_liquidity** | Option<**f64**> | Specify the lower bound of liquidity. Filter for records with liquidity greater than the minimum liquidity value, including those with liquidity equal to the minimum. |  |
**max_liquidity** | Option<**f64**> | Specify the upper bound of liquidity. Filter for records with liquidity less than the maximum liquidity value, including those with liquidity equal to the maximum. |  |
**min_market_cap** | Option<**f64**> | Specify the lower bound of market cap. Filter for records with market cap greater than the minimum market cap value, including those with market cap equal to the minimum. |  |
**max_market_cap** | Option<**f64**> | Specify the upper bound of market cap. Filter for records with market cap less than the maximum market cap value, including those with market cap equal to the maximum. |  |
**min_fdv** | Option<**f64**> | Specify the lower bound of FDV. Filter for records with FDV greater than the minimum FDV value, including those with FDV equal to the minimum. |  |
**max_fdv** | Option<**f64**> | Specify the upper bound of FDV. Filter for records with FDV less than the maximum FDV value, including those with FDV equal to the maximum. |  |
**min_recent_listing_time** | Option<**i32**> | Specify the lower bound of recent listing time. Filter for records with recent listing time greater than the minimum recent listing time value, including those with recent listing time equal to the minimum. |  |
**max_recent_listing_time** | Option<**i32**> | Specify the upper bound of recent listing time. Filter for records with recent listing time less than the maximum recent listing time value, including those with recent listing time equal to the maximum. |  |
**min_last_trade_unix_time** | Option<**i32**> | Specify the lower bound of last trade time. Filter for records with last trade time greater than the minimum last trade time value, including those with last trade time equal to the minimum. |  |
**max_last_trade_unix_time** | Option<**i32**> | Specify the upper bound of last trade time. Filter for records with last trade time less than the maximum last trade time value, including those with last trade time equal to the maximum. |  |
**min_holder** | Option<**i32**> | Specify the minimum number of holders. Filter for records with holder count greater than the minimum holder count value, including those with holder count equal to the minimum. |  |
**min_volume_1m_usd** | Option<**f64**> | Specify the minimum volume in the last minute. Filter for records with volume greater than the minimum volume value, including those with volume equal to the minimum. |  |
**min_volume_5m_usd** | Option<**f64**> | Specify the minimum volume in the last 5 minutes. Filter for records with volume greater than the minimum volume value, including those with volume equal to the minimum. |  |
**min_volume_30m_usd** | Option<**f64**> | Specify the minimum volume in the last 30 minutes. Filter for records with volume greater than the minimum volume value, including those with volume equal to the minimum. |  |
**min_volume_1h_usd** | Option<**f64**> | Specify the minimum volume in the last hour. Filter for records with volume greater than the minimum volume value, including those with volume equal to the minimum. |  |
**min_volume_2h_usd** | Option<**f64**> | Specify the minimum volume in the last two hours. Filter for records with volume greater than the minimum volume value, including those with volume equal to the minimum. |  |
**min_volume_4h_usd** | Option<**f64**> | Specify the minimum volume in the last four hours. Filter for records with volume greater than the minimum volume value, including those with volume equal to the minimum. |  |
**min_volume_8h_usd** | Option<**f64**> | Specify the minimum volume in the last eight hours. Filter for records with volume greater than the minimum volume value, including those with volume equal to the minimum. |  |
**min_volume_24h_usd** | Option<**f64**> | Specify the minimum volume in the last 24 hours. Filter for records with volume greater than the minimum volume value, including those with volume equal to the minimum. |  |
**min_volume_7d_usd** | Option<**f64**> | Specify the minimum volume in the last 7 days. Filter for records with volume greater than the minimum volume value, including those with volume equal to the minimum. |  |
**min_volume_30d_usd** | Option<**f64**> | Specify the minimum volume in the last 30 days. Filter for records with volume greater than the minimum volume value, including those with volume equal to the minimum. |  |
**min_volume_1m_change_percent** | Option<**f64**> | Specify the minimum volume change percentage in the last minute. Filter for records with volume change percentage greater than the minimum volume change percentage value, including those with volume change percentage equal to the minimum. |  |
**min_volume_5m_change_percent** | Option<**f64**> | Specify the minimum volume change percentage in the last 5 minutes. Filter for records with volume change percentage greater than the minimum volume change percentage value, including those with volume change percentage equal to the minimum. |  |
**min_volume_30m_change_percent** | Option<**f64**> | Specify the minimum volume change percentage in the last 30 minutes. Filter for records with volume change percentage greater than the minimum volume change percentage value, including those with volume change percentage equal to the minimum. |  |
**min_volume_1h_change_percent** | Option<**f64**> | Specify the minimum volume change percentage in the last hour. Filter for records with volume change percentage greater than the minimum volume change percentage value, including those with volume change percentage equal to the minimum. |  |
**min_volume_2h_change_percent** | Option<**f64**> | Specify the minimum volume change percentage in the last two hours. Filter for records with volume change percentage greater than the minimum volume change percentage value, including those with volume change percentage equal to the minimum. |  |
**min_volume_4h_change_percent** | Option<**f64**> | Specify the minimum volume change percentage in the last four hours. Filter for records with volume change percentage greater than the minimum volume change percentage value, including those with volume change percentage equal to the minimum. |  |
**min_volume_8h_change_percent** | Option<**f64**> | Specify the minimum volume change percentage in the last eight hours. Filter for records with volume change percentage greater than the minimum volume change percentage value, including those with volume change percentage equal to the minimum. |  |
**min_volume_24h_change_percent** | Option<**f64**> | Specify the minimum volume change percentage in the last 24 hours. Filter for records with volume change percentage greater than the minimum volume change percentage value, including those with volume change percentage equal to the minimum. |  |
**min_volume_7d_change_percent** | Option<**f64**> | Specify the minimum volume change percentage in the last 7 days. Filter for records with volume change percentage greater than the minimum volume change percentage value, including those with volume change percentage equal to the minimum. |  |
**min_volume_30d_change_percent** | Option<**f64**> | Specify the minimum volume change percentage in the last 30 days. Filter for records with volume change percentage greater than the minimum volume change percentage value, including those with volume change percentage equal to the minimum. |  |
**min_price_change_1m_percent** | Option<**f64**> | Specify the minimum price change percentage in the last  minute. Filter for records with price change percentage greater than the minimum price change percentage value, including those with price change percentage equal to the minimum. |  |
**min_price_change_5m_percent** | Option<**f64**> | Specify the minimum price change percentage in the last 5 minutes. Filter for records with price change percentage greater than the minimum price change percentage value, including those with price change percentage equal to the minimum. |  |
**min_price_change_30m_percent** | Option<**f64**> | Specify the minimum price change percentage in the last 30 minutes. Filter for records with price change percentage greater than the minimum price change percentage value, including those with price change percentage equal to the minimum. |  |
**min_price_change_1h_percent** | Option<**f64**> | Specify the minimum price change percentage in the last hour. Filter for records with price change percentage greater than the minimum price change percentage value, including those with price change percentage equal to the minimum. |  |
**min_price_change_2h_percent** | Option<**f64**> | Specify the minimum price change percentage in the last two hours. Filter for records with price change percentage greater than the minimum price change percentage value, including those with price change percentage equal to the minimum. |  |
**min_price_change_4h_percent** | Option<**f64**> | Specify the minimum price change percentage in the last four hours. Filter for records with price change percentage greater than the minimum price change percentage value, including those with price change percentage equal to the minimum. |  |
**min_price_change_8h_percent** | Option<**f64**> | Specify the minimum price change percentage in the last eight hours. Filter for records with price change percentage greater than the minimum price change percentage value, including those with price change percentage equal to the minimum. |  |
**min_price_change_24h_percent** | Option<**f64**> | Specify the minimum price change percentage in the last 24 hours. Filter for records with price change percentage greater than the minimum price change percentage value, including those with price change percentage equal to the minimum. |  |
**min_price_change_7d_percent** | Option<**f64**> | Specify the minimum price change percentage in the last 7 days. Filter for records with price change percentage greater than the minimum price change percentage value, including those with price change percentage equal to the minimum. |  |
**min_price_change_30d_percent** | Option<**f64**> | Specify the minimum price change percentage in the last 30 days. Filter for records with price change percentage greater than the minimum price change percentage value, including those with price change percentage equal to the minimum. |  |
**min_trade_1m_count** | Option<**i32**> | Specify the minimum number of trades in the last minute. Filter for records with trade count greater than the minimum trade count value, including those with trade count equal to the minimum. |  |
**min_trade_5m_count** | Option<**i32**> | Specify the minimum number of trades in the 5 minutes. Filter for records with trade count greater than the minimum trade count value, including those with trade count equal to the minimum. |  |
**min_trade_30m_count** | Option<**i32**> | Specify the minimum number of trades in the last 30 minutes. Filter for records with trade count greater than the minimum trade count value, including those with trade count equal to the minimum. |  |
**min_trade_1h_count** | Option<**i32**> | Specify the minimum number of trades in the last hour. Filter for records with trade count greater than the minimum trade count value, including those with trade count equal to the minimum. |  |
**min_trade_2h_count** | Option<**i32**> | Specify the minimum number of trades in the last two hours. Filter for records with trade count greater than the minimum trade count value, including those with trade count equal to the minimum. |  |
**min_trade_4h_count** | Option<**i32**> | Specify the minimum number of trades in the last four hours. Filter for records with trade count greater than the minimum trade count value, including those with trade count equal to the minimum. |  |
**min_trade_8h_count** | Option<**i32**> | Specify the minimum number of trades in the last eight hours. Filter for records with trade count greater than the minimum trade count value, including those with trade count equal to the minimum. |  |
**min_trade_24h_count** | Option<**i32**> | Specify the minimum number of trades in the last 24 hours. Filter for records with trade count greater than the minimum trade count value, including those with trade count equal to the minimum. |  |
**min_trade_7d_count** | Option<**i32**> | Specify the minimum number of trades in the last 7 days. Filter for records with trade count greater than the minimum trade count value, including those with trade count equal to the minimum. |  |
**min_trade_30d_count** | Option<**i32**> | Specify the minimum number of trades in the last 30 days. Filter for records with trade count greater than the minimum trade count value, including those with trade count equal to the minimum. |  |
**min_global_fees_paid** | Option<**f64**> | Specify the minimum all-time global fee paid amount in SOL. |  |
**offset** | Option<**i32**> | Pagination start position. offset + limit <= 10000 |  |[default to 0]
**limit** | Option<**i32**> | Number of items per page. |  |[default to 100]

### Return type

[**models::TraversableArrayOfObjectResponseType**](TraversableArrayOfObjectResponseType.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


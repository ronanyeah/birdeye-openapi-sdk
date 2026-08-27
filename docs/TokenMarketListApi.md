# \TokenMarketListApi

All URIs are relative to *https://public-api.birdeye.so*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_defi_tokenlist**](TokenMarketListApi.md#get_defi_tokenlist) | **GET** /defi/tokenlist | Token - List (V1)
[**get_defi_v2_markets**](TokenMarketListApi.md#get_defi_v2_markets) | **GET** /defi/v2/markets | Token - All Market List
[**get_defi_v2_tokens_new_listing**](TokenMarketListApi.md#get_defi_v2_tokens_new_listing) | **GET** /defi/v2/tokens/new_listing | Token - New listing
[**get_defi_v3_token_list**](TokenMarketListApi.md#get_defi_v3_token_list) | **GET** /defi/v3/token/list | Token - List (V3)
[**get_defi_v3_token_list_scroll**](TokenMarketListApi.md#get_defi_v3_token_list_scroll) | **GET** /defi/v3/token/list/scroll | Token - List (V3) Scroll



## get_defi_tokenlist

> models::DefiTokenListV1Response get_defi_tokenlist(sort_by, sort_type, x_chain, offset, limit, min_liquidity, max_liquidity, ui_amount_mode)
Token - List (V1)

Retrieve a list of tokens on a specified chain.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**sort_by** | **String** | Specify the sort field. | [required] |[default to v24hUSD]
**sort_type** | **String** | Specify the sort order. | [required] |[default to desc]
**x_chain** | Option<**String**> | A chain name listed in supported networks. |  |[default to solana]
**offset** | Option<**i32**> | Specify the offset for pagination. Filter for records with offset greater than the specified offset value, including those with offset equal to the specified offset. |  |[default to 0]
**limit** | Option<**i32**> | Number of items per page. |  |[default to 50]
**min_liquidity** | Option<**f64**> | Specify the lower bound of liquidity. Filter for records with liquidity greater than the minimum liquidity value, excluding those with liquidity equal to the minimum. |  |[default to 100]
**max_liquidity** | Option<**f64**> | Specify the upper bound of liquidity. Filter for records with liquidity less than the maximum liquidity value, excluding those with liquidity equal to the maximum. |  |
**ui_amount_mode** | Option<**String**> | Indicate whether to use the scaled amount for scaled ui amount tokens. Only support solana |  |[default to scaled]

### Return type

[**models::DefiTokenListV1Response**](DefiTokenListV1Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_defi_v2_markets

> models::DefiTokenMarketsResponse get_defi_v2_markets(address, sort_type, sort_by, x_chain, offset, limit)
Token - All Market List

Retrieve a list of markets for a specified token.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**address** | **String** | The address of the token contract. | [required] |
**sort_type** | **String** | Specify the sort order. | [required] |[default to desc]
**sort_by** | **String** | Specify the sort field. | [required] |[default to liquidity]
**x_chain** | Option<**String**> | A chain name listed in supported networks. |  |[default to solana]
**offset** | Option<**i32**> | Specify the offset for pagination. Filter for records with offset greater than the specified offset value, including those with offset equal to the specified offset. |  |[default to 0]
**limit** | Option<**i32**> | Number of items per page. |  |[default to 10]

### Return type

[**models::DefiTokenMarketsResponse**](DefiTokenMarketsResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_defi_v2_tokens_new_listing

> models::DefiTokenNewListingResponse get_defi_v2_tokens_new_listing(x_chain, time_to, limit, meme_platform_enabled)
Token - New listing

Retrieve a list of newly listed tokens.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**x_chain** | Option<**String**> | A chain name listed in supported networks except Sui. |  |[default to solana]
**time_to** | Option<**i32**> | Specify the end time using unix timestamps in seconds |  |
**limit** | Option<**i32**> | Number of items per page. |  |[default to 10]
**meme_platform_enabled** | Option<**bool**> | Enable to receive token new listing from meme platforms (eg: pump.fun). This filter only supports Solana. |  |[default to false]

### Return type

[**models::DefiTokenNewListingResponse**](DefiTokenNewListingResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_defi_v3_token_list

> models::DefiTokenListV3Response get_defi_v3_token_list(sort_by, sort_type, x_chain, min_liquidity, max_liquidity, min_market_cap, max_market_cap, min_fdv, max_fdv, min_recent_listing_time, max_recent_listing_time, min_last_trade_unix_time, max_last_trade_unix_time, min_holder, min_volume_1m_usd, min_volume_5m_usd, min_volume_30m_usd, min_volume_1h_usd, min_volume_2h_usd, min_volume_4h_usd, min_volume_8h_usd, min_volume_24h_usd, min_volume_7d_usd, min_volume_30d_usd, min_volume_1m_change_percent, min_volume_5m_change_percent, min_volume_30m_change_percent, min_volume_1h_change_percent, min_volume_2h_change_percent, min_volume_4h_change_percent, min_volume_8h_change_percent, min_volume_24h_change_percent, min_volume_7d_change_percent, min_volume_30d_change_percent, min_price_change_1m_percent, min_price_change_5m_percent, min_price_change_30m_percent, min_price_change_1h_percent, min_price_change_2h_percent, min_price_change_4h_percent, min_price_change_8h_percent, min_price_change_24h_percent, min_price_change_7d_percent, min_price_change_30d_percent, min_trade_1m_count, min_trade_5m_count, min_trade_30m_count, min_trade_1h_count, min_trade_2h_count, min_trade_4h_count, min_trade_8h_count, min_trade_24h_count, min_trade_7d_count, min_trade_30d_count, min_global_fees_paid, offset, limit, ui_amount_mode)
Token - List (V3)

Retrieve a list of tokens on a specified chain.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**sort_by** | **String** | Specify the sort field. | [required] |[default to liquidity]
**sort_type** | **String** | Specify the sort order. | [required] |[default to desc]
**x_chain** | Option<**String**> | Solana, Base, BSC, Ethereum, Monad, Fogo, Mantle, Hyperevm, Megaeth, Robinhood network. |  |[default to solana]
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
**ui_amount_mode** | Option<**String**> | Indicate whether to use the scaled amount for scaled ui amount tokens. Only support solana |  |[default to scaled]

### Return type

[**models::DefiTokenListV3Response**](DefiTokenListV3Response.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_defi_v3_token_list_scroll

> models::DefiTokenListV3ScrollResponse get_defi_v3_token_list_scroll(sort_by, sort_type, x_chain, limit, scroll_id, min_liquidity, max_liquidity, min_market_cap, max_market_cap, min_fdv, max_fdv, min_recent_listing_time, max_recent_listing_time, min_last_trade_unix_time, max_last_trade_unix_time, min_holder, min_volume_1m_usd, min_volume_5m_usd, min_volume_30m_usd, min_volume_1h_usd, min_volume_2h_usd, min_volume_4h_usd, min_volume_8h_usd, min_volume_24h_usd, min_volume_7d_usd, min_volume_30d_usd, min_global_fees_paid, min_volume_1m_change_percent, min_volume_5m_change_percent, min_volume_30m_change_percent, min_volume_1h_change_percent, min_volume_2h_change_percent, min_volume_4h_change_percent, min_volume_8h_change_percent, min_volume_24h_change_percent, min_volume_7d_change_percent, min_volume_30d_change_percent, min_price_change_1m_percent, min_price_change_5m_percent, min_price_change_30m_percent, min_price_change_1h_percent, min_price_change_2h_percent, min_price_change_4h_percent, min_price_change_8h_percent, min_price_change_24h_percent, min_price_change_7d_percent, min_price_change_30d_percent, min_trade_1m_count, min_trade_5m_count, min_trade_30m_count, min_trade_1h_count, min_trade_2h_count, min_trade_4h_count, min_trade_8h_count, min_trade_24h_count, min_trade_7d_count, min_trade_30d_count, ui_amount_mode)
Token - List (V3) Scroll

Retrieve up to 5,000 tokens per batch. For the first request, apply any filter parameters except scroll_id. For subsequent requests, provide only the scroll_id parameter using the next_scroll_id value returned previously. Limited to 1 scroll_id per account per 30 seconds.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**sort_by** | **String** | Specify the sort field. | [required] |[default to liquidity]
**sort_type** | **String** | Specify the sort order. | [required] |[default to desc]
**x_chain** | Option<**String**> | Solana, Base, BSC, Ethereum, Monad, Fogo, Mantle, Hyperevm, Megaeth, Robinhood network. |  |[default to solana]
**limit** | Option<**i32**> | Number of items per page. |  |[default to 5000]
**scroll_id** | Option<**String**> | Assign scroll_id to continue fetching data from previous scroll request |  |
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
**min_global_fees_paid** | Option<**f64**> | Specify the minimum all-time global fee paid amount in SOL. |  |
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
**ui_amount_mode** | Option<**String**> | Indicate whether to use the scaled amount for scaled ui amount tokens. Only support solana |  |[default to scaled]

### Return type

[**models::DefiTokenListV3ScrollResponse**](DefiTokenListV3ScrollResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


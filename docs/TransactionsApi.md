# \TransactionsApi

All URIs are relative to *https://public-api.birdeye.so*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_defi_txs_pair**](TransactionsApi.md#get_defi_txs_pair) | **GET** /defi/txs/pair | Trades - Pair
[**get_defi_txs_pair_seek_by_time**](TransactionsApi.md#get_defi_txs_pair_seek_by_time) | **GET** /defi/txs/pair/seek_by_time | Trades - Pair Seek By Time
[**get_defi_txs_token**](TransactionsApi.md#get_defi_txs_token) | **GET** /defi/txs/token | Trades - Token
[**get_defi_txs_token_seek_by_time**](TransactionsApi.md#get_defi_txs_token_seek_by_time) | **GET** /defi/txs/token/seek_by_time | Trades - Token Seek By Time
[**get_defi_v3_token_mint_burn_txs**](TransactionsApi.md#get_defi_v3_token_mint_burn_txs) | **GET** /defi/v3/token/mint-burn-txs | Token - Mint/Burn
[**get_defi_v3_token_txs**](TransactionsApi.md#get_defi_v3_token_txs) | **GET** /defi/v3/token/txs | Trades - Token (V3)
[**get_defi_v3_token_txs_by_volume**](TransactionsApi.md#get_defi_v3_token_txs_by_volume) | **GET** /defi/v3/token/txs-by-volume | Trades - Token Filtered By Volume (V3)
[**get_defi_v3_txs**](TransactionsApi.md#get_defi_v3_txs) | **GET** /defi/v3/txs | Trades - All (V3)
[**get_defi_v3_txs_recent**](TransactionsApi.md#get_defi_v3_txs_recent) | **GET** /defi/v3/txs/recent | Trades - Recent (V3)
[**get_trader_txs_seek_by_time**](TransactionsApi.md#get_trader_txs_seek_by_time) | **GET** /trader/txs/seek_by_time | Trader - Trades Seek By Time



## get_defi_txs_pair

> models::TraversableArrayOfObjectResponseType get_defi_txs_pair(address, sort_type, x_chain, offset, limit, tx_type, ui_amount_mode)
Trades - Pair

Retrieve a list of trades of a specified pair.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**address** | **String** | The address of a pair contract | [required] |
**sort_type** | **String** | Specify the sort order. | [required] |[default to desc]
**x_chain** | Option<**String**> | A chain name listed in supported networks. |  |[default to solana]
**offset** | Option<**i32**> | Make sure offset + limit <= 10000 |  |[default to 0]
**limit** | Option<**i32**> | Number of items per page. |  |[default to 50]
**tx_type** | Option<**String**> |  |  |[default to swap]
**ui_amount_mode** | Option<**String**> | Indicate whether to use the scaled amount for scaled ui amount tokens. Only support solana |  |[default to scaled]

### Return type

[**models::TraversableArrayOfObjectResponseType**](TraversableArrayOfObjectResponseType.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_defi_txs_pair_seek_by_time

> models::TraversableArrayOfObjectResponseType get_defi_txs_pair_seek_by_time(address, x_chain, offset, limit, tx_type, before_time, after_time, ui_amount_mode)
Trades - Pair Seek By Time

Retrieve a list of trades of a specified pair with time bound option.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**address** | **String** | The address of a pair contract | [required] |
**x_chain** | Option<**String**> | A chain name listed in supported networks. |  |[default to solana]
**offset** | Option<**i32**> | Pagination start position. offset + limit <= 10000 |  |[default to 0]
**limit** | Option<**i32**> | Number of items per page. |  |[default to 50]
**tx_type** | Option<**String**> |  |  |[default to swap]
**before_time** | Option<**i32**> | Specify the time seeked before using unix timestamps in seconds |  |
**after_time** | Option<**i32**> | Specify the time seeked after using unix timestamps in seconds |  |
**ui_amount_mode** | Option<**String**> | Indicate whether to use the scaled amount for scaled ui amount tokens. Only support solana |  |[default to scaled]

### Return type

[**models::TraversableArrayOfObjectResponseType**](TraversableArrayOfObjectResponseType.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_defi_txs_token

> models::TraversableArrayOfObjectResponseType get_defi_txs_token(address, sort_type, x_chain, offset, limit, tx_type, ui_amount_mode)
Trades - Token

Retrieve a list of trades of a specified token.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**address** | **String** | The address of the token contract. | [required] |
**sort_type** | **String** | Specify the sort order. | [required] |[default to desc]
**x_chain** | Option<**String**> | A chain name listed in supported networks. |  |[default to solana]
**offset** | Option<**i32**> | Make sure offset + limit <= 10000 |  |[default to 0]
**limit** | Option<**i32**> | Number of items per page. |  |[default to 50]
**tx_type** | Option<**String**> |  |  |[default to swap]
**ui_amount_mode** | Option<**String**> | Indicate whether to use the scaled amount for scaled ui amount tokens. Only support solana |  |[default to scaled]

### Return type

[**models::TraversableArrayOfObjectResponseType**](TraversableArrayOfObjectResponseType.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_defi_txs_token_seek_by_time

> models::TraversableArrayOfObjectResponseType get_defi_txs_token_seek_by_time(address, x_chain, offset, limit, tx_type, before_time, after_time, ui_amount_mode)
Trades - Token Seek By Time

Retrieve a list of trades of a specified token with time bound option.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**address** | **String** | The address of the token contract. | [required] |
**x_chain** | Option<**String**> | A chain name listed in supported networks. |  |[default to solana]
**offset** | Option<**i32**> | Pagination start position. offset + limit <= 10000 |  |[default to 0]
**limit** | Option<**i32**> | Number of items per page. |  |[default to 100]
**tx_type** | Option<**String**> |  |  |[default to swap]
**before_time** | Option<**i32**> | Specify the time seeked before using unix timestamps in seconds |  |
**after_time** | Option<**i32**> | Specify the time seeked after using unix timestamps in seconds |  |
**ui_amount_mode** | Option<**String**> | Indicate whether to use the scaled amount for scaled ui amount tokens. Only support solana |  |[default to scaled]

### Return type

[**models::TraversableArrayOfObjectResponseType**](TraversableArrayOfObjectResponseType.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_defi_v3_token_mint_burn_txs

> models::DefiTokenMintBurnTxsResponse get_defi_v3_token_mint_burn_txs(address, sort_by, sort_type, r#type, x_chain, after_time, before_time, offset, limit)
Token - Mint/Burn

Retrieve the mint/burn transaction list of a specified token. Only support solana

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**address** | **String** | The address of the token contract. | [required] |
**sort_by** | **String** | Specify the sort order for mint/burn transactions. Filter for records with sort order equal to the specified sort order. | [required] |[default to block_time]
**sort_type** | **String** | Specify the sort order. | [required] |[default to desc]
**r#type** | **String** | Specify the type of mint/burn transactions. Filter for records with type equal to the specified type. | [required] |[default to all]
**x_chain** | Option<**String**> | Solana network only. |  |[default to solana]
**after_time** | Option<**i32**> | Specify the lower bound of time. Filter for records with time greater than the specified after time value, excluding those with time equal to the specified after time. |  |
**before_time** | Option<**i32**> | Specify the upper bound of time. Filter for records with time less than the specified before time value, excluding those with time equal to the specified before time. |  |
**offset** | Option<**i32**> | Pagination start position. offset + limit <= 10000 |  |[default to 0]
**limit** | Option<**i32**> | Number of items per page. |  |[default to 100]

### Return type

[**models::DefiTokenMintBurnTxsResponse**](DefiTokenMintBurnTxsResponse.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_defi_v3_token_txs

> models::TraversableArrayOfObjectResponseType get_defi_v3_token_txs(address, x_chain, offset, limit, sort_by, sort_type, tx_type, source, owner, pool_id, before_time, after_time, before_block_number, after_block_number, ui_amount_mode)
Trades - Token (V3)

Retrieve a list of trades with various filters of a specified token.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**address** | **String** | The address of the token contract. | [required] |
**x_chain** | Option<**String**> | A chain name listed in supported networks. |  |[default to solana]
**offset** | Option<**i32**> | Make sure offset + limit <= 10000 |  |[default to 0]
**limit** | Option<**i32**> | Number of items per page. |  |[default to 100]
**sort_by** | Option<**String**> |  |  |[default to block_unix_time]
**sort_type** | Option<**String**> | Specify the sort order. |  |[default to desc]
**tx_type** | Option<**String**> |  |  |[default to swap]
**source** | Option<**String**> | Source of the liquidity (AMMs). Only support solana. |  |
**owner** | Option<**String**> | The address of the wallet. |  |
**pool_id** | Option<**String**> | The address of the liquidity pool. |  |
**before_time** | Option<**i32**> | Specify the time seeked before using unix timestamps in seconds |  |
**after_time** | Option<**i32**> | Specify the time seeked after using unix timestamps in seconds |  |
**before_block_number** | Option<**i32**> | Specify the upper bound of block_number for the filter range, excluding values equal to before_block_number. |  |
**after_block_number** | Option<**i32**> | Specify the lower bound of block_number for the filter range, excluding values equal to after_block_number. |  |
**ui_amount_mode** | Option<**String**> | Indicate whether to use the scaled amount for scaled ui amount tokens. Only support solana |  |[default to scaled]

### Return type

[**models::TraversableArrayOfObjectResponseType**](TraversableArrayOfObjectResponseType.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_defi_v3_token_txs_by_volume

> models::TraversableArrayOfObjectResponseType get_defi_v3_token_txs_by_volume(token_address, volume_type, sort_type, x_chain, min_volume, max_volume, sort_by, tx_type, source, owner, before_time, after_time, ui_amount_mode, offset, limit)
Trades - Token Filtered By Volume (V3)

Retrieve a list of trades with various filters of a specified token with volume (value).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**token_address** | **String** | The address of the token contract. | [required] |
**volume_type** | **String** | Volume type value to be filtered | [required] |
**sort_type** | **String** | Specify the sort order. | [required] |[default to desc]
**x_chain** | Option<**String**> | Solana network only. |  |[default to solana]
**min_volume** | Option<**f64**> | Minimum volume value, support up to 3 decimals |  |
**max_volume** | Option<**f64**> | Maximum volume value, support up to 3 decimals |  |
**sort_by** | Option<**String**> |  |  |[default to block_unix_time]
**tx_type** | Option<**String**> |  |  |[default to swap]
**source** | Option<**String**> | Source of the liquidity (AMMs). Only support solana. |  |
**owner** | Option<**String**> | The address of the wallet. |  |
**before_time** | Option<**i32**> | Specify the time seeked before using unix timestamps in seconds |  |
**after_time** | Option<**i32**> | Specify the time seeked after using unix timestamps in seconds |  |
**ui_amount_mode** | Option<**String**> | Indicate whether to use the scaled amount for scaled ui amount tokens. Only support solana |  |[default to scaled]
**offset** | Option<**i32**> | Make sure offset + limit <= 10000 |  |[default to 0]
**limit** | Option<**i32**> | Number of items per page. |  |[default to 100]

### Return type

[**models::TraversableArrayOfObjectResponseType**](TraversableArrayOfObjectResponseType.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_defi_v3_txs

> models::TraversableArrayOfObjectResponseType get_defi_v3_txs(x_chain, offset, limit, sort_by, sort_type, tx_type, source, owner, pool_id, before_time, after_time, before_block_number, after_block_number, ui_amount_mode)
Trades - All (V3)

Retrieve a list of trades with various filters.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**x_chain** | Option<**String**> | A chain name listed in supported networks. |  |[default to solana]
**offset** | Option<**i32**> | Make sure offset + limit <= 10000 |  |[default to 0]
**limit** | Option<**i32**> | Number of items per page. |  |[default to 100]
**sort_by** | Option<**String**> |  |  |[default to block_unix_time]
**sort_type** | Option<**String**> | Specify the sort order. |  |[default to desc]
**tx_type** | Option<**String**> |  |  |[default to swap]
**source** | Option<**String**> | Source of the liquidity (AMMs). Only support solana. |  |
**owner** | Option<**String**> | The address of the wallet. |  |
**pool_id** | Option<**String**> | The address of the liquidity pool. |  |
**before_time** | Option<**i32**> | Specify the time seeked before using unix timestamps in seconds |  |
**after_time** | Option<**i32**> | Specify the time seeked after using unix timestamps in seconds |  |
**before_block_number** | Option<**i32**> | Specify the upper bound of block_number for the filter range, excluding values equal to before_block_number. |  |
**after_block_number** | Option<**i32**> | Specify the lower bound of block_number for the filter range, excluding values equal to after_block_number. |  |
**ui_amount_mode** | Option<**String**> | Indicate whether to use the scaled amount for scaled ui amount tokens. Only support solana |  |[default to scaled]

### Return type

[**models::TraversableArrayOfObjectResponseType**](TraversableArrayOfObjectResponseType.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_defi_v3_txs_recent

> models::TraversableArrayOfObjectResponseType get_defi_v3_txs_recent(x_chain, offset, limit, tx_type, owner, before_time, after_time, before_block_number, after_block_number, ui_amount_mode)
Trades - Recent (V3)

Retrieve a list of recent trades.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**x_chain** | Option<**String**> | A chain name listed in supported networks. |  |[default to solana]
**offset** | Option<**i32**> | Make sure offset + limit <= 10000 |  |[default to 0]
**limit** | Option<**i32**> | Number of items per page. |  |[default to 100]
**tx_type** | Option<**String**> |  |  |[default to swap]
**owner** | Option<**String**> | The address of the wallet. |  |
**before_time** | Option<**i32**> | Specify the time seeked before using unix timestamps in seconds |  |
**after_time** | Option<**i32**> | Specify the time seeked after using unix timestamps in seconds |  |
**before_block_number** | Option<**i32**> | Specify the upper bound of block_number for the filter range, excluding values equal to before_block_number. |  |
**after_block_number** | Option<**i32**> | Specify the lower bound of block_number for the filter range, excluding values equal to after_block_number. |  |
**ui_amount_mode** | Option<**String**> | Indicate whether to use the scaled amount for scaled ui amount tokens. Only support solana |  |[default to scaled]

### Return type

[**models::TraversableArrayOfObjectResponseType**](TraversableArrayOfObjectResponseType.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_trader_txs_seek_by_time

> models::TraversableArrayOfObjectResponseType get_trader_txs_seek_by_time(address, x_chain, offset, limit, tx_type, before_time, after_time, ui_amount_mode)
Trader - Trades Seek By Time

Retrieve a list of trades of a trader with time bound option.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**address** | **String** | The address of a trader. | [required] |
**x_chain** | Option<**String**> | A chain name listed in supported networks. |  |[default to solana]
**offset** | Option<**i32**> | Pagination start position. offset + limit <= 10000 |  |[default to 0]
**limit** | Option<**i32**> | Number of items per page. |  |[default to 100]
**tx_type** | Option<**String**> |  |  |
**before_time** | Option<**i32**> | Specify the time seeked before using unix timestamps in seconds |  |
**after_time** | Option<**i32**> | Specify the time seeked after using unix timestamps in seconds |  |
**ui_amount_mode** | Option<**String**> | Indicate whether to use the scaled amount for scaled ui amount tokens. Only support solana |  |[default to scaled]

### Return type

[**models::TraversableArrayOfObjectResponseType**](TraversableArrayOfObjectResponseType.md)

### Authorization

[apiKeyAuth](../README.md#apiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


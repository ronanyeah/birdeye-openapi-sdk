# MarketHistoryResponseTypeDataItemsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**unix_time** | Option<**i32**> | The Unix timestamp in seconds (UTC timezone) of the beginning of the aggregated time frame. | [optional]
**volume_usd** | Option<**f64**> | The total trading volume in USD for the corresponding time frame. | [optional]
**trade_count** | Option<**f64**> | The total number of trades during the corresponding time frame. | [optional]
**active_trading_tokens** | Option<**f64**> | The number of unique tokens with at least one trade during the corresponding time frame. | [optional]
**stable_coin_market_cap** | Option<**f64**> | The total market capitalization (USD) of all stablecoins on the selected blockchain at the end of the corresponding time frame. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# DefiTokenPriceStatsWithTimeframesObjectDataInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**unix_time_update_price** | **i32** | Unix timestamp of when the data was updated | 
**time_frame** | **String** | Time period for the data (e.g., '24h', '2d', '3d') | 
**price** | **f64** | Current token price | 
**price_change_percent** | **f64** | Percentage change in price over the specified timeframe | 
**high** | **f64** | Highest price during the timeframe | 
**low** | **f64** | Lowest price during the timeframe | 
**scaled_price** | Option<**f64**> | Current token scaled price | [optional]
**scaled_high** | Option<**f64**> | Highest scaled price during the timeframe | [optional]
**scaled_low** | Option<**f64**> | Lowest scaled price during the timeframe | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



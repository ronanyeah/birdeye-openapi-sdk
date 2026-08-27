# DefiPriceVolumeObject

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**price** | **f64** | Latest token price in the requested quote currency. | 
**update_unix_time** | **i32** | Unix timestamp in seconds when the price-volume snapshot was last updated. | 
**update_human_time** | **String** | Human-readable timestamp of the latest snapshot update. | 
**volume_usd** | **f64** | Trading volume in USD over the requested timeframe. | 
**volume_change_percent** | **f64** | Percentage change in trading volume versus the previous equivalent timeframe. | 
**price_change_percent** | **f64** | Percentage change in price over the requested timeframe. | 
**is_scaled_ui_token** | Option<**bool**> | True when the token uses Solana Token-2022 scaled UI amounts. | [optional]
**scaled_value** | Option<**f64**> | Latest price adjusted by the scaled UI multiplier. Present for scaled UI tokens. | [optional]
**multiplier** | Option<**f64**> | Scaled UI multiplier applied to raw token values for Token-2022 assets. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



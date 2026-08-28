# DefiHistoryPriceUnixResponseData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | **f64** | Historical token price in the requested quote currency. | 
**update_unix_time** | **i32** | Unix timestamp in seconds of the matched historical price record. | 
**price_change24h** | **f64** | 24-hour percentage price change relative to the matched historical price point. | 
**is_scaled_ui_token** | Option<**bool**> | True when the token uses Solana Token-2022 scaled UI amounts. | [optional]
**scaled_value** | Option<**f64**> | Historical price adjusted by the scaled UI multiplier. Present for scaled UI tokens. | [optional]
**multiplier** | Option<**f64**> | Scaled UI multiplier applied to raw token values for Token-2022 assets. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



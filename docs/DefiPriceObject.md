# DefiPriceObject

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | **f64** | Latest token price in the requested quote currency, typically USD. | 
**update_unix_time** | **i32** | Unix timestamp in seconds when this price point was last updated. | 
**update_human_time** | **String** | Human-readable timestamp of the latest price update. | 
**price_change24h** | **f64** | Percentage price change over the last 24 hours. | 
**price_in_native** | Option<**f64**> | Latest token price quoted in the chain's native asset when available. | [optional]
**liquidity** | Option<**f64**> | Current token liquidity in USD when liquidity lookup is enabled and available. | [optional]
**is_scaled_ui_token** | Option<**bool**> | True when the token uses Solana Token-2022 scaled UI amounts. | [optional]
**scaled_value** | Option<**f64**> | Latest price adjusted by the token's scaled UI multiplier. Present for scaled UI tokens. | [optional]
**multiplier** | Option<**f64**> | Scaled UI multiplier applied to raw token-denominated values for Token-2022 assets. | [optional]
**scaled_price_in_native** | Option<**f64**> | Latest native-asset price adjusted by the scaled UI multiplier. Present for scaled UI tokens. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



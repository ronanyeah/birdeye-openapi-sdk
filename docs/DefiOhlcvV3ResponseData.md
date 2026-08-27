# DefiOhlcvV3ResponseData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**is_scaled_ui_token** | Option<**bool**> | True when the token uses Solana Token-2022 scaled UI amounts. | [optional]
**multiplier** | Option<**f64**> | Scaled UI multiplier applied to price and volume fields for Token-2022 assets. | [optional]
**items** | Option<[**Vec<models::DefiOhlcvV3ResponseDataItemsInner>**](DefiOhlcvV3ResponseDataItemsInner.md)> | Candle list ordered by timestamp. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



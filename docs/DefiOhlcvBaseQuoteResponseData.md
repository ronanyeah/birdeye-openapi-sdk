# DefiOhlcvBaseQuoteResponseData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**is_scaled_ui_token_base** | Option<**bool**> | True when the base token uses Solana Token-2022 scaled UI amounts. | [optional]
**is_scaled_ui_token_quote** | Option<**bool**> | True when the quote token uses Solana Token-2022 scaled UI amounts. | [optional]
**multiplier_base** | Option<**f64**> | Scaled UI multiplier for the base token when it uses Token-2022 scaled UI amounts. | [optional]
**multiplier_quote** | Option<**f64**> | Scaled UI multiplier for the quote token when it uses Token-2022 scaled UI amounts. | [optional]
**items** | Option<[**Vec<models::DefiOhlcvBaseQuoteResponseDataItemsInner>**](DefiOhlcvBaseQuoteResponseDataItemsInner.md)> | Base/quote candle list ordered by timestamp. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



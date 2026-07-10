# TokenHolderProfileResponseDataToken

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**creation_time** | Option<**i32**> | Token creation time as unix timestamp | [optional]
**market_cap** | Option<**f64**> | Current market cap in USD | [optional]
**liquidity** | Option<**f64**> | Current liquidity in USD | [optional]
**volume_1h** | Option<**f64**> | Total trade volume in token amount over the selected interval | [optional]
**volume_1h_usd** | Option<**f64**> | Total trade volume in USD over the selected interval | [optional]
**buy_volume_1h** | Option<**f64**> | Buy volume in token amount over the selected interval | [optional]
**buy_volume_1h_usd** | Option<**f64**> | Buy volume in USD over the selected interval | [optional]
**sell_volume_1h** | Option<**f64**> | Sell volume in token amount over the selected interval | [optional]
**sell_volume_1h_usd** | Option<**f64**> | Sell volume in USD over the selected interval | [optional]
**is_scaled_ui_token** | Option<**bool**> | Whether this token has scaled UI amount. Always returned regardless of ui_amount_mode. | [optional]
**top10_holder** | Option<[**models::TokenHolderProfileResponseDataTokenTop10Holder**](TokenHolderProfileResponseDataTokenTop10Holder.md)> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



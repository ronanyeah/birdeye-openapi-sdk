# WalletTokenHolding

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**address** | Option<**String**> | Token mint or contract address. | [optional]
**decimals** | Option<**i32**> | Number of token decimals. | [optional]
**balance** | Option<[**models::LegacyAssetMovementAmount**](LegacyAssetMovementAmount.md)> |  | [optional]
**ui_amount** | Option<**f64**> | Human-readable token amount after decimals are applied. | [optional]
**chain_id** | Option<**String**> | Network identifier for the token balance. | [optional]
**network** | Option<**String**> | Network name when the response uses `network` instead of `chainId`. | [optional]
**name** | Option<**String**> | Token display name. | [optional]
**symbol** | Option<**String**> | Token symbol. | [optional]
**icon** | Option<**String**> | Icon URL for the token when returned. | [optional]
**logo_uri_alt** | Option<**String**> | Logo URL for the token when using camelCase fields. | [optional]
**logo_uri** | Option<**String**> | Logo URL for the token when using snake_case fields. | [optional]
**price_usd** | Option<**f64**> | Latest token price in USD. | [optional]
**price** | Option<**f64**> | Latest token price in USD when the response uses `price`. | [optional]
**value_usd** | Option<**f64**> | Current USD value of the token balance. | [optional]
**value** | Option<[**models::LegacyAssetMovementAmount**](LegacyAssetMovementAmount.md)> |  | [optional]
**amount** | Option<**f64**> | Human-readable token amount when the response uses `amount`. | [optional]
**is_scaled_ui_token** | Option<**bool**> | Whether the token uses Solana Token-2022 scaled UI amounts. | [optional]
**multiplier** | Option<**f64**> | Scaled UI multiplier for Token-2022 assets when available. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



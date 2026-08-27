# V3AssetMovement

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**symbol** | Option<**String**> | Token symbol for this leg. | [optional]
**name** | Option<**String**> | Token name when available. | [optional]
**address** | Option<**String**> | Token mint or contract address. | [optional]
**decimals** | Option<**i32**> | Number of token decimals. | [optional]
**price** | Option<**f64**> | Indexed USD price of the token at the transaction time. | [optional]
**amount** | Option<[**models::LegacyAssetMovementAmount**](LegacyAssetMovementAmount.md)> |  | [optional]
**ui_amount** | Option<**f64**> | Human-readable token amount after decimals are applied. | [optional]
**ui_change_amount** | Option<**f64**> | Signed human-readable balance change for this leg. | [optional]
**nearest_price** | Option<**f64**> | Closest indexed USD price near the transaction time when available. | [optional]
**change_amount** | Option<[**models::LegacyAssetMovementAmount**](LegacyAssetMovementAmount.md)> |  | [optional]
**r#type** | Option<**String**> | Low-level event type for this leg such as `split`, `burn`, or `transfer`. | [optional]
**type_swap** | Option<**String**> | Swap direction marker for this leg, such as `from` or `to`. | [optional]
**is_scaled_ui_token** | Option<**bool**> | Whether this token uses Solana Token-2022 scaled UI amounts. | [optional]
**multiplier** | Option<**f64**> | Scaled UI multiplier for Token-2022 assets when available. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



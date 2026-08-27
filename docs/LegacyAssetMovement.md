# LegacyAssetMovement

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**symbol** | Option<**String**> | Token symbol for this leg. | [optional]
**name** | Option<**String**> | Token name when available. | [optional]
**decimals** | Option<**i32**> | Number of decimals used by the token. | [optional]
**address** | Option<**String**> | Token mint or contract address. | [optional]
**mint** | Option<**String**> | Mint or token contract address on some EVM responses. | [optional]
**amount** | Option<[**models::LegacyAssetMovementAmount**](LegacyAssetMovementAmount.md)> |  | [optional]
**ui_amount** | Option<**f64**> | Human-readable token amount after decimals are applied. | [optional]
**price** | Option<**f64**> | Indexed USD price for this token at the exact transaction time when available. | [optional]
**nearest_price** | Option<**f64**> | Closest indexed USD price near the transaction time when the exact trade-time price is unavailable. | [optional]
**change_amount** | Option<[**models::LegacyAssetMovementAmount**](LegacyAssetMovementAmount.md)> |  | [optional]
**ui_change_amount** | Option<**f64**> | Signed human-readable balance change for this leg. | [optional]
**fee_info** | Option<**std::collections::HashMap<String, serde_json::Value>**> | Optional fee metadata for this leg. | [optional]
**r#type** | Option<**String**> | Low-level event type for this leg such as `log`, `burn`, `mintTo`, or `transfer`. | [optional]
**type_swap_alt** | Option<**String**> | Legacy swap direction marker for this leg, such as `from` or `to`. | [optional]
**type_swap** | Option<**String**> | Swap direction marker for this leg in snake_case responses, such as `from` or `to`. | [optional]
**is_scaled_ui_token** | Option<**bool**> | Whether this token uses Solana Token-2022 scaled UI amounts. | [optional]
**multiplier** | Option<**f64**> | Scaled UI multiplier for Token-2022 assets when available. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



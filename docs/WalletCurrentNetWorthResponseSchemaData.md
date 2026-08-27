# WalletCurrentNetWorthResponseSchemaData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**wallet_address** | Option<**String**> | Wallet address whose net worth was calculated. | [optional]
**currency** | Option<**String**> | Display currency used for valuation. | [optional]
**total_value** | Option<[**models::LegacyAssetMovementAmount**](LegacyAssetMovementAmount.md)> |  | [optional]
**current_timestamp** | Option<**String**> | Timestamp when the valuation snapshot was computed. | [optional]
**items** | Option<[**Vec<models::WalletTokenHolding>**](WalletTokenHolding.md)> | Assets contributing to the current net-worth snapshot. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



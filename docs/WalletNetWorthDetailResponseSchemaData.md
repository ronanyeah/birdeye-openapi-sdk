# WalletNetWorthDetailResponseSchemaData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**wallet_address** | Option<**String**> | Wallet address whose detail snapshot was requested. | [optional]
**currency** | Option<**String**> | Display currency used for valuation. | [optional]
**net_worth** | Option<**f64**> | Net worth at the resolved timestamp. | [optional]
**requested_timestamp** | Option<**String**> | Timestamp originally requested by the caller. | [optional]
**resolved_timestamp** | Option<**String**> | Timestamp actually used after alignment to an available snapshot. | [optional]
**net_assets** | Option<[**Vec<models::WalletNetWorthDetailResponseSchemaDataNetAssetsInner>**](WalletNetWorthDetailResponseSchemaDataNetAssetsInner.md)> | Asset rows contributing to the net-worth snapshot. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



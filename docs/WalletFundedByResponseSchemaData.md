# WalletFundedByResponseSchemaData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**funders** | Option<[**Vec<models::WalletFundedByResponseSchemaDataFundersInner>**](WalletFundedByResponseSchemaDataFundersInner.md)> | Wallets associated with the first funding event. | [optional]
**token_address** | Option<**String**> | Token address used to fund the wallet. | [optional]
**token_decimals** | Option<**i32**> | Number of decimals for the funding token. | [optional]
**block_number** | Option<**i32**> | Block or slot number of the first funding event. | [optional]
**unix_time** | Option<**i32**> | Unix timestamp in seconds of the first funding event. | [optional]
**amount** | Option<[**models::LegacyAssetMovementAmount**](LegacyAssetMovementAmount.md)> |  | [optional]
**tx_hash** | Option<**String**> | Transaction hash of the first funding event. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



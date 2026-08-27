# WalletTxFirstFundedResponseSchemaDataValue

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tx_hash** | Option<**String**> | Transaction hash of the first funding event. | [optional]
**block_unix_time** | Option<**i32**> | Unix timestamp in seconds of the first funding event. | [optional]
**block_number** | Option<**i32**> | Block or slot number of the first funding event. | [optional]
**balance_change** | Option<[**models::LegacyAssetMovementAmount**](LegacyAssetMovementAmount.md)> |  | [optional]
**token_address** | Option<**String**> | Token address that funded the wallet. | [optional]
**token_decimals** | Option<**i32**> | Number of token decimals for the funding asset. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



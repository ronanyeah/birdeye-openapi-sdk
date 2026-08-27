# WalletBalanceChangeResponseSchemaDataItemsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**time** | Option<**String**> | Human-readable event time. | [optional]
**block_number** | Option<[**models::WalletTxListResponseSchemaDataValueInnerBlockNumber**](WalletTxListResponseSchemaDataValueInnerBlockNumber.md)> |  | [optional]
**block_unix_time** | Option<**i32**> | Block timestamp in Unix seconds. | [optional]
**address** | Option<**String**> | Wallet address whose balance changed. | [optional]
**token_account** | Option<**String**> | Token account or balance slot address. | [optional]
**tx_hash** | Option<**String**> | Transaction signature or hash. | [optional]
**pre_balance** | Option<[**models::LegacyAssetMovementAmount**](LegacyAssetMovementAmount.md)> |  | [optional]
**post_balance** | Option<[**models::LegacyAssetMovementAmount**](LegacyAssetMovementAmount.md)> |  | [optional]
**amount** | Option<[**models::LegacyAssetMovementAmount**](LegacyAssetMovementAmount.md)> |  | [optional]
**token_info** | Option<**std::collections::HashMap<String, serde_json::Value>**> | Metadata for the token whose balance changed. | [optional]
**r#type** | Option<**String**> | Machine-readable event type. | [optional]
**type_text** | Option<**String**> | Human-readable event type. | [optional]
**change_type** | Option<**String**> | Machine-readable change-direction classification. | [optional]
**change_type_text** | Option<**String**> | Human-readable change-direction label. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



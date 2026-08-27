# WalletTxListResponseSchemaDataValueInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tx_hash** | Option<**String**> | Transaction signature or hash. | [optional]
**block_number** | Option<[**models::WalletTxListResponseSchemaDataValueInnerBlockNumber**](WalletTxListResponseSchemaDataValueInnerBlockNumber.md)> |  | [optional]
**block_time** | Option<[**models::WalletTxListResponseSchemaDataValueInnerBlockNumber**](WalletTxListResponseSchemaDataValueInnerBlockNumber.md)> |  | [optional]
**status** | Option<**bool**> | Whether the transaction succeeded. | [optional]
**from** | Option<**String**> | Sender wallet or account address. | [optional]
**to** | Option<**String**> | Recipient wallet or account address. | [optional]
**fee** | Option<[**models::LegacyAssetMovementAmount**](LegacyAssetMovementAmount.md)> |  | [optional]
**main_action** | Option<**String**> | Primary interpreted action of the transaction. | [optional]
**balance_change** | Option<**Vec<std::collections::HashMap<String, serde_json::Value>>**> | Balance changes associated with the transaction. | [optional]
**contract_label** | Option<**String**> | Optional human-readable contract or protocol label. | [optional]
**token_transfers** | Option<**Vec<std::collections::HashMap<String, serde_json::Value>>**> | Token transfer events parsed from the transaction. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



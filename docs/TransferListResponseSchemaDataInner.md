# TransferListResponseSchemaDataInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**time** | Option<**String**> | Human-readable time of the transfer. | [optional]
**block_number** | Option<**i32**> | Block or slot number of the transfer. | [optional]
**unix_time** | Option<**i32**> | Unix timestamp in seconds of the transfer. | [optional]
**token_address** | Option<**String**> | Token mint or contract address being transferred. | [optional]
**from_address** | Option<**String**> | Sender wallet address. | [optional]
**to_address** | Option<**String**> | Recipient wallet address. | [optional]
**from_token_account** | Option<**String**> | Source token account when the chain exposes token-account addresses. | [optional]
**to_token_account** | Option<**String**> | Destination token account when the chain exposes token-account addresses. | [optional]
**amount** | Option<[**models::LegacyAssetMovementAmount**](LegacyAssetMovementAmount.md)> |  | [optional]
**ui_amount** | Option<**f64**> | Human-readable token amount transferred. | [optional]
**price** | Option<**f64**> | Indexed token price in USD at the transfer time. | [optional]
**value** | Option<**f64**> | USD value of the transfer at the transfer time. | [optional]
**tx_hash** | Option<**String**> | Transaction signature or hash of the transfer. | [optional]
**flow** | Option<**String**> | Direction of the transfer relative to the queried wallet, such as `in` or `out`. | [optional]
**token_info** | Option<**std::collections::HashMap<String, serde_json::Value>**> | Token metadata for the transferred asset. | [optional]
**action** | Option<**String**> | Interpreted transfer action label. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



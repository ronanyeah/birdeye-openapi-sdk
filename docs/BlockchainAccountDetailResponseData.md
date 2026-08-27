# BlockchainAccountDetailResponseData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | Option<**String**> | Decoded account type or parser label when Birdeye recognizes the account layout. | [optional]
**program** | Option<**String**> | Program family associated with the account data parser. | [optional]
**lamports** | Option<**i64**> | Lamport balance currently held by the account. | [optional]
**data** | Option<**String**> | Base64 encoded account data. | [optional]
**data_parsed** | Option<**std::collections::HashMap<String, serde_json::Value>**> | Best-effort parsed account data when Birdeye has a decoder for this account type. | [optional]
**owner** | Option<**String**> | Program id that owns the account. | [optional]
**executable** | Option<**bool**> | Whether the account is executable. | [optional]
**rent_epoch** | Option<**i64**> | Next epoch at which rent is due, or the sentinel value used by Solana runtime for rent-exempt accounts. | [optional]
**is_on_curve** | Option<**bool**> | Whether the address lies on the Ed25519 curve and can be a normal wallet keypair. | [optional]
**decode_error** | Option<**String**> | Decoder error message when raw data could not be parsed into a known layout. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



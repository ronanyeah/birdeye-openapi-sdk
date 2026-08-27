# WalletNetWorthHistoryResponseSchemaData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**wallet_address** | Option<**String**> | Wallet address whose history was requested. | [optional]
**currency** | Option<**String**> | Display currency used for valuation. | [optional]
**current_timestamp** | Option<**String**> | Timestamp of the latest history point in the response. | [optional]
**past_timestamp** | Option<**String**> | Start timestamp of the requested comparison window. | [optional]
**history** | Option<[**Vec<models::WalletNetWorthHistoryResponseSchemaDataHistoryInner>**](WalletNetWorthHistoryResponseSchemaDataHistoryInner.md)> | Historical net-worth points for the wallet. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



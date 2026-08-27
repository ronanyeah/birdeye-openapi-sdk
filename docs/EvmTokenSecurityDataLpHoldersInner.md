# EvmTokenSecurityDataLpHoldersInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**address** | Option<**String**> | LP holder or locker address. | [optional]
**tag** | Option<**String**> | Human-readable label for the LP holder, such as a locker provider name. | [optional]
**value** | Option<[**models::SolanaTokenSecurityDataCreatorBalance**](SolanaTokenSecurityDataCreatorBalance.md)> |  | [optional]
**is_contract** | Option<[**models::EvmTokenSecurityDataLpHoldersInnerIsContract**](EvmTokenSecurityDataLpHoldersInnerIsContract.md)> |  | [optional]
**balance** | Option<[**models::SolanaTokenSecurityDataCreatorBalance**](SolanaTokenSecurityDataCreatorBalance.md)> |  | [optional]
**percent** | Option<[**models::SolanaTokenSecurityDataCreatorBalance**](SolanaTokenSecurityDataCreatorBalance.md)> |  | [optional]
**nft_list** | Option<**Vec<std::collections::HashMap<String, serde_json::Value>>**> | Associated NFT positions when the locker or LP position is NFT-based. | [optional]
**is_locked** | Option<[**models::EvmTokenSecurityDataLpHoldersInnerIsContract**](EvmTokenSecurityDataLpHoldersInnerIsContract.md)> |  | [optional]
**locked_detail** | Option<[**Vec<models::EvmTokenSecurityDataLpHoldersInnerLockedDetailInner>**](EvmTokenSecurityDataLpHoldersInnerLockedDetailInner.md)> | Detailed lock tranches for this LP holder when available. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



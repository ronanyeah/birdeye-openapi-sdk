# EvmTokenSecurityDataLpHoldersInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**address** | Option<**String**> | LP holder or locker address. | [optional]
**tag** | Option<**String**> | Human-readable label for the LP holder, such as a locker provider name. | [optional]
**value** | Option<**serde_json::Value**> |  | [optional]
**is_contract** | Option<**serde_json::Value**> |  | [optional]
**balance** | Option<**serde_json::Value**> |  | [optional]
**percent** | Option<**serde_json::Value**> |  | [optional]
**nft_list** | Option<**Vec<std::collections::HashMap<String, serde_json::Value>>**> | Associated NFT positions when the locker or LP position is NFT-based. | [optional]
**is_locked** | Option<**serde_json::Value**> |  | [optional]
**locked_detail** | Option<[**Vec<models::EvmTokenSecurityDataLpHoldersInnerLockedDetailInner>**](EvmTokenSecurityDataLpHoldersInnerLockedDetailInner.md)> | Detailed lock tranches for this LP holder when available. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



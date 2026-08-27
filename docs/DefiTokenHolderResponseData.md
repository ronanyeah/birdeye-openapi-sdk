# DefiTokenHolderResponseData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**holder** | Option<**i32**> | Total holder count. In token_account mode this follows the existing token-account holder stats; in wallet mode this is wallet-level holder count. | [optional]
**top10_hold_percent** | Option<**f64**> | Percentage of token supply held by the top 10 holders. In wallet mode this is calculated by wallet-level holder distribution. | [optional]
**items** | Option<[**Vec<models::DefiTokenHolderResponseDataItemsInner>**](DefiTokenHolderResponseDataItemsInner.md)> | List of token holders sorted by balance. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



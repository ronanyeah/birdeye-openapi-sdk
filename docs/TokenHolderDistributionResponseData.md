# TokenHolderDistributionResponseData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**token_address** | **String** | The token address the distribution was computed for. | 
**mode** | **Mode** | The filter mode the result was computed with. `percent` = holders within the [min_percent, max_percent] supply range, `top` = the top_n holders by supply share. (enum: percent, top) | 
**summary** | [**models::TokenHolderDistributionResponseDataSummary**](TokenHolderDistributionResponseDataSummary.md) |  | 
**holders** | [**Vec<models::TokenHolderDistributionResponseDataHoldersInner>**](TokenHolderDistributionResponseDataHoldersInner.md) | The matching holders, ordered by holding descending. Returned only when include_list=true; otherwise an empty array. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



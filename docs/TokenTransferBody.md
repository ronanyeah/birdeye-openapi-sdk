# TokenTransferBody

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**token_address** | **String** | Address of the token to retrieve transfers for. | 
**time_from** | Option<**f64**> | Start of the transfer time range as a Unix timestamp. | [optional]
**time_to** | Option<**f64**> | End of the transfer time range as a Unix timestamp. | [optional]
**from_amount** | Option<**f64**> | Minimum token amount to include. | [optional]
**to_amount** | Option<**f64**> | Maximum token amount to include. | [optional]
**from_value** | Option<**f64**> | Minimum transfer value in USD to include. | [optional]
**to_value** | Option<**f64**> | Maximum transfer value in USD to include. | [optional]
**from_wallet** | Option<**String**> | Address of the sender wallet. | [optional]
**to_wallet** | Option<**String**> | Address of the recipient wallet. | [optional]
**cursor** | Option<**String**> | Cursor used to retrieve the next page of results. | [optional]
**limit** | Option<**f64**> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



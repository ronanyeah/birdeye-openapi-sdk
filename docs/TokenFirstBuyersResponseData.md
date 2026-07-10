# TokenFirstBuyersResponseData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**token_address** | Option<**String**> | Token mint address | [optional]
**flow** | Option<**Flow**> | Trade flow direction (enum: buy) | [optional]
**page_summary** | Option<[**models::TokenFirstBuyersResponseDataPageSummary**](TokenFirstBuyersResponseDataPageSummary.md)> |  | [optional]
**buyers** | Option<[**Vec<models::TokenFirstBuyersResponseDataBuyersInner>**](TokenFirstBuyersResponseDataBuyersInner.md)> | List of the first wallets that bought the token, ordered from earliest to latest. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# TokenWalletTagsTrackerResponseData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**token_address** | Option<**String**> | The token mint address the series were computed for. | [optional]
**time_frame** | Option<**String**> | The time frame each bucket covers. Echoed back under the same name the request used: callers passing the legacy `interval` receive `interval` instead. | [optional]
**groups** | Option<[**models::TokenWalletTagsTrackerResponseDataGroups**](TokenWalletTagsTrackerResponseDataGroups.md)> |  | [optional]
**has_more** | Option<**bool**> | Whether more buckets exist after the returned range. | [optional]
**next_time_from** | Option<**i32**> | Pass back as time_from to fetch the next page. Present only when has_more is true. Echoed under the name matching the request: callers using the legacy from_time receive next_from_time instead. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



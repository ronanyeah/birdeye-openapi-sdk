# TokenWalletTagsTrackerDetailsResponseData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**token_address** | Option<**String**> | The token mint address the drilldown was computed for. | [optional]
**time_frame** | Option<**String**> | The time frame each bucket covers, echoing the request. | [optional]
**items** | Option<[**Vec<models::TokenWalletTagsTrackerDetailsResponseDataItemsInner>**](TokenWalletTagsTrackerDetailsResponseDataItemsInner.md)> | Time buckets in the requested window, ordered by time ascending. Buckets with no activity are omitted; at most limit_bucket buckets are returned. | [optional]
**has_more** | Option<**bool**> | Whether more buckets exist after the returned range. | [optional]
**next_time_from** | Option<**i32**> | Pass back as time_from to fetch the next page. Present only when has_more is true. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



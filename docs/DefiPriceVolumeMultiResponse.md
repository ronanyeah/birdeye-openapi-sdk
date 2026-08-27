# DefiPriceVolumeMultiResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**success** | **bool** | Whether the request completed successfully. | 
**data** | [**std::collections::HashMap<String, models::DefiPriceVolumeObject>**](DefiPriceVolumeObject.md) | Map keyed by token address. Each value is the latest price-volume snapshot for that token, or `null` when data is unavailable. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



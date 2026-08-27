# DefiOhlcvBaseQuoteResponseDataItemsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**o** | **f64** | Open exchange rate at the start of the candle. | 
**h** | **f64** | Highest exchange rate during the candle. | 
**l** | **f64** | Lowest exchange rate during the candle. | 
**c** | **f64** | Close exchange rate at the end of the candle. | 
**v_base** | Option<**f64**> | Traded base-token volume during the candle. | [optional]
**v_quote** | Option<**f64**> | Traded quote-token volume during the candle. | [optional]
**unix_time** | **i32** | Unix timestamp in seconds for the candle open time. | 
**scaled_o** | Option<**f64**> | Open exchange rate adjusted by scaled UI rules when applicable. | [optional]
**scaled_h** | Option<**f64**> | High exchange rate adjusted by scaled UI rules when applicable. | [optional]
**scaled_l** | Option<**f64**> | Low exchange rate adjusted by scaled UI rules when applicable. | [optional]
**scaled_c** | Option<**f64**> | Close exchange rate adjusted by scaled UI rules when applicable. | [optional]
**scaled_v_base** | Option<**f64**> | Base-token volume adjusted by scaled UI rules when applicable. | [optional]
**scaled_v_quote** | Option<**f64**> | Quote-token volume adjusted by scaled UI rules when applicable. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



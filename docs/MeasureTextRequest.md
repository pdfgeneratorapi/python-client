# MeasureTextRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**unit** | **str** | The unit of every width and height, given and returned. | [optional] [default to 'cm']
**texts** | [**List[MeasureTextRequestTextsInner]**](MeasureTextRequestTextsInner.md) | The texts to measure, at most 20. | 

## Example

```python
from pdf_generator_api_client.models.measure_text_request import MeasureTextRequest

# TODO update the JSON string below
json = "{}"
# create an instance of MeasureTextRequest from a JSON string
measure_text_request_instance = MeasureTextRequest.from_json(json)
# print the JSON string representation of the object
print(MeasureTextRequest.to_json())

# convert the object into a dict
measure_text_request_dict = measure_text_request_instance.to_dict()
# create an instance of MeasureTextRequest from a dict
measure_text_request_from_dict = MeasureTextRequest.from_dict(measure_text_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



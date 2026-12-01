# MeasureText200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**response** | [**List[MeasureText200ResponseResponseInner]**](MeasureText200ResponseResponseInner.md) |  | [optional] 
**meta** | [**MeasureText200ResponseMeta**](MeasureText200ResponseMeta.md) |  | [optional] 

## Example

```python
from pdf_generator_api_client.models.measure_text200_response import MeasureText200Response

# TODO update the JSON string below
json = "{}"
# create an instance of MeasureText200Response from a JSON string
measure_text200_response_instance = MeasureText200Response.from_json(json)
# print the JSON string representation of the object
print(MeasureText200Response.to_json())

# convert the object into a dict
measure_text200_response_dict = measure_text200_response_instance.to_dict()
# create an instance of MeasureText200Response from a dict
measure_text200_response_from_dict = MeasureText200Response.from_dict(measure_text200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



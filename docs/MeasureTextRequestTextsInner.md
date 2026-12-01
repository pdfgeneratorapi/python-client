# MeasureTextRequestTextsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**text** | **str** | The text, as it will be printed. | 
**width** | **float** | The width of the text box, without padding or border, in &#x60;unit&#x60;. | 
**font_size** | **int** | The font size in pixels, as a text component&#39;s &#x60;fontSize&#x60;. | 
**font_family** | **str** | A font &#x60;id&#x60; from &#x60;GET /fonts&#x60;. | [optional] [default to 'opensans']
**font_type** | **List[str]** | The font styles that change the text&#39;s width. | [optional] 
**line_height** | **float** | The line height relative to the font size, as a text component&#39;s &#x60;lineHeight&#x60;. | [optional] [default to 1.15]
**letter_spacing** | **float** | The space added between characters, in pixels, as a text component&#39;s &#x60;letterSpacing&#x60;; a negative value tightens them. The width, lines and height include it. | [optional] [default to 0]

## Example

```python
from pdf_generator_api_client.models.measure_text_request_texts_inner import MeasureTextRequestTextsInner

# TODO update the JSON string below
json = "{}"
# create an instance of MeasureTextRequestTextsInner from a JSON string
measure_text_request_texts_inner_instance = MeasureTextRequestTextsInner.from_json(json)
# print the JSON string representation of the object
print(MeasureTextRequestTextsInner.to_json())

# convert the object into a dict
measure_text_request_texts_inner_dict = measure_text_request_texts_inner_instance.to_dict()
# create an instance of MeasureTextRequestTextsInner from a dict
measure_text_request_texts_inner_from_dict = MeasureTextRequestTextsInner.from_dict(measure_text_request_texts_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



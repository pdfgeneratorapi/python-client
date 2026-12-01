# GetTemplateLibraryItems200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**response** | [**List[TemplateDefinition]**](TemplateDefinition.md) |  | [optional] 

## Example

```python
from pdf_generator_api_client.models.get_template_library_items200_response import GetTemplateLibraryItems200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetTemplateLibraryItems200Response from a JSON string
get_template_library_items200_response_instance = GetTemplateLibraryItems200Response.from_json(json)
# print the JSON string representation of the object
print(GetTemplateLibraryItems200Response.to_json())

# convert the object into a dict
get_template_library_items200_response_dict = get_template_library_items200_response_instance.to_dict()
# create an instance of GetTemplateLibraryItems200Response from a dict
get_template_library_items200_response_from_dict = GetTemplateLibraryItems200Response.from_dict(get_template_library_items200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



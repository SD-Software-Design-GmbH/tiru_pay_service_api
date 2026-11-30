# FileDownloadUrl

A time-limited URL the file can be downloaded from directly, without further authentication.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** |  | 

## Example

```python
from tiru_pay_service_api.models.file_download_url import FileDownloadUrl

# TODO update the JSON string below
json = "{}"
# create an instance of FileDownloadUrl from a JSON string
file_download_url_instance = FileDownloadUrl.from_json(json)
# print the JSON string representation of the object
print(FileDownloadUrl.to_json())

# convert the object into a dict
file_download_url_dict = file_download_url_instance.to_dict()
# create an instance of FileDownloadUrl from a dict
file_download_url_from_dict = FileDownloadUrl.from_dict(file_download_url_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



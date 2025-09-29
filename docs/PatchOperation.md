# SellingPartnerApiForListingsItems.PatchOperation

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**op** | **String** | Type of JSON Patch operation. Supported JSON Patch operations include `add`, `replace`, `merge` and `delete`. Refer to <https://tools.ietf.org/html/rfc6902>. | 
**path** | **String** | JSON Pointer path of the element to patch. Refer to [JavaScript Object Notation (JSON) Patch](https://tools.ietf.org/html/rfc6902) for more information. | 
**value** | **[Object]** | JSON value to `add`, `replace`, `merge` or `delete`. | [optional] 


<a name="OpEnum"></a>
## Enum: OpEnum


* `add` (value: `"add"`)

* `replace` (value: `"replace"`)

* `merge` (value: `"merge"`)

* `_delete` (value: `"delete"`)





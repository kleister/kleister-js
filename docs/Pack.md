# Pack

Model to represent pack

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | A ULID | [optional] [readonly] [default to undefined]
**avatar** | [**PackAvatar**](PackAvatar.md) |  | [optional] [default to undefined]
**slug** | **string** |  | [optional] [default to undefined]
**name** | **string** |  | [optional] [default to undefined]
**website** | **string** |  | [optional] [default to undefined]
**_public** | **boolean** |  | [optional] [default to undefined]
**created_at** | **string** |  | [optional] [readonly] [default to undefined]
**updated_at** | **string** |  | [optional] [readonly] [default to undefined]

## Example

```typescript
import { Pack } from 'kleisterjs';

const instance: Pack = {
    id,
    avatar,
    slug,
    name,
    website,
    _public,
    created_at,
    updated_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

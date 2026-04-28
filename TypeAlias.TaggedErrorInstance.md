[resultar](../wiki/Home) / TaggedErrorInstance

# Type Alias: TaggedErrorInstance\<Tag, MessageTemplate, Base\>

> **TaggedErrorInstance**\<`Tag`, `MessageTemplate`, `Base`\> = `Base` & `Readonly`\<`TemplateProps`\<`MessageTemplate`\>\> & `object`

Defined in: [tagged-error.ts:131](https://github.com/inaiat/resultar/blob/fbd7c700ba43339fdbb3d5fda6d9ddec0a4a54aa/src/tagged-error.ts#L131)

## Type Declaration

### \_tag

> `readonly` **\_tag**: `Tag`

### fingerprint

> `readonly` **fingerprint**: readonly \[`Tag`, `MessageTemplate`\]

### messageTemplate

> `readonly` **messageTemplate**: `MessageTemplate`

### findCause()

> **findCause**\<`T`\>(`ErrorClass`): `T` \| `undefined`

#### Type Parameters

##### T

`T` *extends* `Error`

#### Parameters

##### ErrorClass

`ErrorClass`\<`T`\>

#### Returns

`T` \| `undefined`

### toJSON()

> **toJSON**(): `object`

#### Returns

`object`

## Type Parameters

### Tag

`Tag` *extends* `string`

### MessageTemplate

`MessageTemplate` *extends* `string`

### Base

`Base` *extends* `Error` = `Error`

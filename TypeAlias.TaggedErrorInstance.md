[resultar](../wiki/Home) / TaggedErrorInstance

# Type Alias: TaggedErrorInstance\<Tag, MessageTemplate, Base\>

> **TaggedErrorInstance**\<`Tag`, `MessageTemplate`, `Base`\> = `Base` & `Readonly`\<`TemplateProps`\<`MessageTemplate`\>\> & `object`

Defined in: [tagged-error.ts:131](https://github.com/inaiat/resultar/blob/be56a8ae17285d45b06534fa9fa218f1da9d306f/src/tagged-error.ts#L131)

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

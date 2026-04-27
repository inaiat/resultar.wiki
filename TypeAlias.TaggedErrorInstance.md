[resultar](../wiki/Home) / TaggedErrorInstance

# Type Alias: TaggedErrorInstance\<Tag, MessageTemplate, Base\>

> **TaggedErrorInstance**\<`Tag`, `MessageTemplate`, `Base`\> = `Base` & `Readonly`\<`TemplateProps`\<`MessageTemplate`\>\> & `object`

Defined in: [tagged-error.ts:131](https://github.com/inaiat/resultar/blob/e0d22be45788e11516c17bd49da8f49033aa17f7/src/tagged-error.ts#L131)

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

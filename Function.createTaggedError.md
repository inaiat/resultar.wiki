[resultar](../wiki/Home) / createTaggedError

# Function: createTaggedError()

> **createTaggedError**\<`Tag`, `MessageTemplate`, `Base`\>(`options`): [`TaggedErrorClass`](../wiki/TypeAlias.TaggedErrorClass)\<`Tag`, `MessageTemplate`, `Base`\>

Defined in: [tagged-error.ts:301](https://github.com/inaiat/resultar/blob/18979f2855a07a0c2f61e77945835498d9f2a247/src/tagged-error.ts#L301)

## Type Parameters

### Tag

`Tag` *extends* `string`

### MessageTemplate

`MessageTemplate` *extends* `string` = `"$message"`

### Base

`Base` *extends* `Error` = `Error`

## Parameters

### options

`Omit`\<[`TaggedErrorOptions`](../wiki/Interface.TaggedErrorOptions)\<`Tag`, `MessageTemplate`, `Base`\>, `"message"`\> & `object`

## Returns

[`TaggedErrorClass`](../wiki/TypeAlias.TaggedErrorClass)\<`Tag`, `MessageTemplate`, `Base`\>

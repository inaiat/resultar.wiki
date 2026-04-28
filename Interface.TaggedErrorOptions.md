[resultar](../wiki/Home) / TaggedErrorOptions

# Interface: TaggedErrorOptions\<Tag, MessageTemplate, Base\>

Defined in: [tagged-error.ts:121](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/tagged-error.ts#L121)

## Type Parameters

### Tag

`Tag` *extends* `string`

### MessageTemplate

`MessageTemplate` *extends* `string`

### Base

`Base` *extends* `Error` = `Error`

## Properties

### extends?

> `readonly` `optional` **extends?**: `ErrorBaseConstructor`\<`Base`\>

Defined in: [tagged-error.ts:126](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/tagged-error.ts#L126)

***

### message?

> `readonly` `optional` **message?**: `MessageTemplate`

Defined in: [tagged-error.ts:127](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/tagged-error.ts#L127)

***

### name

> `readonly` **name**: `Tag`

Defined in: [tagged-error.ts:128](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/tagged-error.ts#L128)

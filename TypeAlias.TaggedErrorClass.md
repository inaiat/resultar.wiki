[resultar](../wiki/Home) / TaggedErrorClass

# Type Alias: TaggedErrorClass()\<Tag, MessageTemplate, Base\>

> **TaggedErrorClass**\<`Tag`, `MessageTemplate`, `Base`\> = [`TaggedErrorInstance`](../wiki/TypeAlias.TaggedErrorInstance)\<`Tag`, `MessageTemplate`, `Base`\>

Defined in: [tagged-error.ts:144](https://github.com/inaiat/resultar/blob/7e7e85d030aa9516e9cb5373ae8d3e4ec3fccc4b/src/tagged-error.ts#L144)

## Type Parameters

### Tag

`Tag` *extends* `string`

### MessageTemplate

`MessageTemplate` *extends* `string`

### Base

`Base` *extends* `Error` = `Error`

> **new TaggedErrorClass**(...`args`): [`TaggedErrorInstance`](../wiki/TypeAlias.TaggedErrorInstance)\<`Tag`, `MessageTemplate`, `Base`\>

## Parameters

### args

...`TaggedErrorConstructorArgs`\<`MessageTemplate`\>

## Returns

[`TaggedErrorInstance`](../wiki/TypeAlias.TaggedErrorInstance)\<`Tag`, `MessageTemplate`, `Base`\>

## Properties

### tag

> `readonly` **tag**: `Tag`

Defined in: [tagged-error.ts:152](https://github.com/inaiat/resultar/blob/7e7e85d030aa9516e9cb5373ae8d3e4ec3fccc4b/src/tagged-error.ts#L152)

## Methods

### err()

> **err**\<`This`\>(`this`, ...`args`): [`ErrResult`](../wiki/Interface.ErrResult)\<`never`, `ErrorClassInstance`\<`This`\>\>

Defined in: [tagged-error.ts:153](https://github.com/inaiat/resultar/blob/7e7e85d030aa9516e9cb5373ae8d3e4ec3fccc4b/src/tagged-error.ts#L153)

#### Type Parameters

##### This

`This` *extends* (...`args`) => `Error`

#### Parameters

##### this

`This`

##### args

...`TaggedErrorConstructorArgs`\<`MessageTemplate`\>

#### Returns

[`ErrResult`](../wiki/Interface.ErrResult)\<`never`, `ErrorClassInstance`\<`This`\>\>

***

### is()

> **is**(`value`): `value is TaggedErrorInstance<Tag, MessageTemplate, Base>`

Defined in: [tagged-error.ts:157](https://github.com/inaiat/resultar/blob/7e7e85d030aa9516e9cb5373ae8d3e4ec3fccc4b/src/tagged-error.ts#L157)

#### Parameters

##### value

`unknown`

#### Returns

`value is TaggedErrorInstance<Tag, MessageTemplate, Base>`

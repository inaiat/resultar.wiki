[resultar](../wiki/Home) / okAsync

# Function: okAsync()

> **okAsync**\<`T`, `E`\>(`value`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

Returns a ResultAsync instance that is immediately resolved with a Result.ok(value).

## Type Parameters

• **T**

• **E** = `never`

## Parameters

• **value**: `T`

The value to be wrapped in a Result.ok.

## Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

A ResultAsync instance with the given value and error type E.

## Defined in

[result-async.ts:395](https://github.com/inaiat/resultar/blob/87e79a51f089d794dd7f01ad28617b699bdfc3c5/src/result-async.ts#L395)

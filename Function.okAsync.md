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

[result-async.ts:386](https://github.com/inaiat/resultar/blob/1a552f211f69956d0e4749aa75c1f0e3c68234bb/src/result-async.ts#L386)

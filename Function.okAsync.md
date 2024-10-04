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

[result-async.ts:368](https://github.com/inaiat/resultar/blob/6a27262b51ff7c861bc70ad0a00f4c04ad2b262c/src/result-async.ts#L368)

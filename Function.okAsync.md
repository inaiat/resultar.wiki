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

[result-async.ts:372](https://github.com/inaiat/resultar/blob/5f0c68b6c2f8089b0b1790ca6fd0910ef436295c/src/result-async.ts#L372)

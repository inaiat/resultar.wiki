[resultar](../wiki/Home) / errAsync

# Function: errAsync()

> **errAsync**\<`T`, `E`\>(`error`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

Returns a ResultAsync instance that is immediately resolved with a Result.err(error).

## Type Parameters

• **T** = `never`

• **E** = `unknown`

## Parameters

• **error**: `E`

The error to be wrapped in a Result.err.

## Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

A ResultAsync instance with the given error and value type T.

## Defined in

[result-async.ts:373](https://github.com/inaiat/resultar/blob/96c3a320cb529dfb9320e788fa63f3263a00ecec/src/result-async.ts#L373)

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

[result-async.ts:373](https://github.com/inaiat/resultar/blob/5f0c68b6c2f8089b0b1790ca6fd0910ef436295c/src/result-async.ts#L373)

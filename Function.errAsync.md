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

[result-async.ts:396](https://github.com/inaiat/resultar/blob/87e79a51f089d794dd7f01ad28617b699bdfc3c5/src/result-async.ts#L396)

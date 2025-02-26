[resultar](../wiki/Home) / errAsync

# Function: errAsync()

> **errAsync**\<`T`, `E`\>(`error`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

Defined in: [result-async.ts:463](https://github.com/inaiat/resultar/blob/4897de9753fe809148a5be9d5871d1d73a8e4c30/src/result-async.ts#L463)

Returns a ResultAsync instance that is immediately resolved with a Result.err(error).

## Type Parameters

• **T** = `never`

• **E** = `unknown`

## Parameters

### error

`E`

The error to be wrapped in a Result.err.

## Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

A ResultAsync instance with the given error and value type T.

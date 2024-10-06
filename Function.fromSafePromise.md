[resultar](../wiki/Home) / fromSafePromise

# Function: fromSafePromise()

> **fromSafePromise**\<`T`, `E`\>(`promise`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

Returns a ResultAsync instance that is resolved with a Result.ok(value) or Result.err(error)
based on the provided promise.

## Type Parameters

• **T**

• **E** = `never`

## Parameters

• **promise**: `PromiseLike`\<`T`\>

The promise to be wrapped in a ResultAsync.

## Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

A ResultAsync instance with the given promise and error type E.

## Defined in

[result-async.ts:375](https://github.com/inaiat/resultar/blob/5f0c68b6c2f8089b0b1790ca6fd0910ef436295c/src/result-async.ts#L375)

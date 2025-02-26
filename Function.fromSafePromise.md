[resultar](../wiki/Home) / fromSafePromise

# Function: fromSafePromise()

> **fromSafePromise**\<`T`, `E`\>(`promise`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

Defined in: [result-async.ts:465](https://github.com/inaiat/resultar/blob/0be9e1f0b10f944d4579a2d885fb6a78ebe84044/src/result-async.ts#L465)

Returns a ResultAsync instance that is resolved with a Result.ok(value) or Result.err(error)
based on the provided promise.

## Type Parameters

• **T**

• **E** = `never`

## Parameters

### promise

`PromiseLike`\<`T`\>

The promise to be wrapped in a ResultAsync.

## Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

A ResultAsync instance with the given promise and error type E.

[resultar](../wiki/Home) / fromPromise

# Function: fromPromise()

> **fromPromise**\<`T`, `E`\>(`promise`, `errorFn`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

Returns a ResultAsync instance that is resolved with a Result.ok(value) or Result.err(error)
based on the provided promise.

## Type Parameters

• **T**

• **E**

## Parameters

• **promise**: `PromiseLike`\<`T`\>

The promise to be wrapped in a ResultAsync.

• **errorFn**

A function that transforms the error from the promise into the error type E.

## Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

A ResultAsync instance with the given promise and error type E.

## Defined in

[result-async.ts:397](https://github.com/inaiat/resultar/blob/1f9c2e476cb0851d013f37e3c134473733db254d/src/result-async.ts#L397)

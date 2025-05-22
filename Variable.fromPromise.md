[resultar](../wiki/Home) / fromPromise

# Variable: fromPromise()

> `const` **fromPromise**: \<`T`, `E`\>(`promise`, `errorFn`) => [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\> = `ResultAsync.fromPromise`

Defined in: [result-async.ts:474](https://github.com/inaiat/resultar/blob/3071e0b7d2974a529b8e46f5e415ad8d07136a6e/src/result-async.ts#L474)

Returns a ResultAsync instance that is resolved with a Result.ok(value) or Result.err(error)
based on the provided promise.

## Type Parameters

### T

`T`

### E

`E`

## Parameters

### promise

`PromiseLike`\<`T`\>

The promise to be wrapped in a ResultAsync.

### errorFn

(`e`) => `E`

A function that transforms the error from the promise into the error type E.

## Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

A ResultAsync instance with the given promise and error type E.

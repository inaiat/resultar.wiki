[resultar](../wiki/Home) / fromPromise

# Variable: fromPromise

> `const` **fromPromise**: \<`T`, `E`\>(`promise`, `errorFn`) => [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\> = `ResultAsync.fromPromise`

Defined in: [result-async.ts:735](https://github.com/inaiat/resultar/blob/7e7e85d030aa9516e9cb5373ae8d3e4ec3fccc4b/src/result-async.ts#L735)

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

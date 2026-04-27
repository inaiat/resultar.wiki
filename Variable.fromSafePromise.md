[resultar](../wiki/Home) / fromSafePromise

# Variable: fromSafePromise

> `const` **fromSafePromise**: \<`T`, `E`\>(`promise`) => [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\> = `ResultAsync.fromSafePromise`

Defined in: [result-async.ts:736](https://github.com/inaiat/resultar/blob/7e7e85d030aa9516e9cb5373ae8d3e4ec3fccc4b/src/result-async.ts#L736)

Returns a ResultAsync instance that is resolved with a Result.ok(value) or Result.err(error)
based on the provided promise.

## Type Parameters

### T

`T`

### E

`E` = `never`

## Parameters

### promise

`PromiseLike`\<`T`\>

The promise to be wrapped in a ResultAsync.

## Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

A ResultAsync instance with the given promise and error type E.

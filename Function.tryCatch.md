[resultar](../wiki/Home) / tryCatch

# Function: tryCatch()

> **tryCatch**\<`T`, `E`\>(`fn`, `errorFn`?): [`Result`](../wiki/Class.Result)\<`T`, `E`\>

Defined in: [result.ts:630](https://github.com/inaiat/resultar/blob/5caa9df4ac131a038a8cf00ddf06f3184ee68ed1/src/result.ts#L630)

Creates a `Result` by running a function that might throw.
If the function throws, the error will be caught and returned as an `Err`.
If the function succeeds, the value will be wrapped in an `Ok`.

## Type Parameters

• **T**

• **E**

## Parameters

### fn

() => `Exclude`\<`T`, `Promise`\<`unknown`\>\>

The function to execute, which might throw an error

### errorFn?

(`e`) => `E`

Optional function to transform the thrown error before wrapping in `Err`

## Returns

[`Result`](../wiki/Class.Result)\<`T`, `E`\>

A `Result` containing either the function's return value or the caught error

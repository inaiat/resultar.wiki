[resultar](../wiki/Home) / tryCatch

# Function: tryCatch()

> **tryCatch**\<`T`, `E`\>(`fn`, `errorFn`?): [`Result`](../wiki/Class.Result)\<`T`, `E`\>

Defined in: [result.ts:622](https://github.com/inaiat/resultar/blob/0be9e1f0b10f944d4579a2d885fb6a78ebe84044/src/result.ts#L622)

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

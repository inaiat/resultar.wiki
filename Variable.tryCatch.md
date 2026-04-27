[resultar](../wiki/Home) / tryCatch

# Variable: tryCatch

> `const` **tryCatch**: \<`T`, `E`\>(`fn`, `errorFn?`) => [`Result`](../wiki/TypeAlias.Result)\<`T`, `E`\> = `Result.tryCatch`

Defined in: [result.ts:862](https://github.com/inaiat/resultar/blob/7e7e85d030aa9516e9cb5373ae8d3e4ec3fccc4b/src/result.ts#L862)

## Type Parameters

### T

`T`

### E

`E`

## Parameters

### fn

() => `Exclude`\<`T`, `Promise`\<`unknown`\>\>

### errorFn?

(`e`) => `E`

## Returns

[`Result`](../wiki/TypeAlias.Result)\<`T`, `E`\>

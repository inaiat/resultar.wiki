[resultar](../wiki/Home) / tryCatch

# Variable: tryCatch

> `const` **tryCatch**: \<`T`, `E`\>(`fn`, `errorFn?`) => [`Result`](../wiki/TypeAlias.Result)\<`T`, `E`\> = `Result.tryCatch`

Defined in: [result.ts:862](https://github.com/inaiat/resultar/blob/be56a8ae17285d45b06534fa9fa218f1da9d306f/src/result.ts#L862)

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

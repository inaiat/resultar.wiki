[resultar](../wiki/Home) / tryCatch

# Variable: tryCatch

> `const` **tryCatch**: \<`T`, `E`\>(`fn`, `errorFn?`) => [`Result`](../wiki/TypeAlias.Result)\<`T`, `E`\> = `Result.tryCatch`

Defined in: [result.ts:862](https://github.com/inaiat/resultar/blob/e0d22be45788e11516c17bd49da8f49033aa17f7/src/result.ts#L862)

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

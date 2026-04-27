[resultar](../wiki/Home) / fromThrowable

# Variable: fromThrowable

> `const` **fromThrowable**: \<`Fn`, `E`\>(`fn`, `errorFn?`) => (...`args`) => [`Result`](../wiki/TypeAlias.Result)\<`ReturnType`\<`Fn`\>, `E`\> = `Result.fromThrowable`

Defined in: [result.ts:857](https://github.com/inaiat/resultar/blob/be56a8ae17285d45b06534fa9fa218f1da9d306f/src/result.ts#L857)

## Type Parameters

### Fn

`Fn` *extends* (...`args`) => `unknown`

### E

`E`

## Parameters

### fn

`Fn`

### errorFn?

(`e`) => `E`

## Returns

(...`args`) => [`Result`](../wiki/TypeAlias.Result)\<`ReturnType`\<`Fn`\>, `E`\>

[resultar](../wiki/Home) / fromThrowable

# Variable: fromThrowable

> `const` **fromThrowable**: \<`Fn`, `E`\>(`fn`, `errorFn?`) => (...`args`) => [`Result`](../wiki/TypeAlias.Result)\<`ReturnType`\<`Fn`\>, `E`\> = `Result.fromThrowable`

Defined in: [result.ts:857](https://github.com/inaiat/resultar/blob/7e7e85d030aa9516e9cb5373ae8d3e4ec3fccc4b/src/result.ts#L857)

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

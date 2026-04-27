[resultar](../wiki/Home) / fromThrowable

# Variable: fromThrowable

> `const` **fromThrowable**: \<`Fn`, `E`\>(`fn`, `errorFn?`) => (...`args`) => [`Result`](../wiki/TypeAlias.Result)\<`ReturnType`\<`Fn`\>, `E`\> = `Result.fromThrowable`

Defined in: [result.ts:857](https://github.com/inaiat/resultar/blob/e0d22be45788e11516c17bd49da8f49033aa17f7/src/result.ts#L857)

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

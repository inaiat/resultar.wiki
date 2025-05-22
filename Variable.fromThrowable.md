[resultar](../wiki/Home) / fromThrowable

# Variable: fromThrowable()

> `const` **fromThrowable**: \<`Fn`, `E`\>(`fn`, `errorFn?`) => (...`args`) => [`Result`](../wiki/Class.Result)\<`ReturnType`\<`Fn`\>, `E`\> = `Result.fromThrowable`

Defined in: [result.ts:628](https://github.com/inaiat/resultar/blob/3071e0b7d2974a529b8e46f5e415ad8d07136a6e/src/result.ts#L628)

Wraps a function with a try catch, creating a new function with the same
arguments but returning `Ok` if successful, `Err` if the function throws

## Type Parameters

### Fn

`Fn` *extends* (...`args`) => `unknown`

### E

`E`

## Parameters

### fn

`Fn`

function to wrap with ok on success or err on failure

### errorFn?

(`e`) => `E`

when an error is thrown, this will wrap the error result if provided

## Returns

> (...`args`): [`Result`](../wiki/Class.Result)\<`ReturnType`\<`Fn`\>, `E`\>

### Parameters

#### args

...`Parameters`\<`Fn`\>

### Returns

[`Result`](../wiki/Class.Result)\<`ReturnType`\<`Fn`\>, `E`\>

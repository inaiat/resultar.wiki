[resultar](../wiki/Home) / fromThrowableAsync

# Variable: fromThrowableAsync()

> `const` **fromThrowableAsync**: \<`A`, `T`, `E`\>(`fn`, `errorFn?`) => (...`args`) => [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\> = `ResultAsync.fromThrowable`

Defined in: [result-async.ts:477](https://github.com/inaiat/resultar/blob/3071e0b7d2974a529b8e46f5e415ad8d07136a6e/src/result-async.ts#L477)

Wraps a async function with a try catch, creating a new function with the same
arguments but returning `Ok` if successful, `Err` if the function throws

## Type Parameters

### A

`A` *extends* readonly `any`[]

### T

`T`

### E

`E`

## Parameters

### fn

(...`args`) => `Promise`\<`T`\>

function to wrap with ok on success or err on failure

### errorFn?

(`err`) => `E`

when an error is thrown, this will wrap the error result if provided

## Returns

a new function that returns a `ResultAsync`

> (...`args`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

### Parameters

#### args

...`A`

### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

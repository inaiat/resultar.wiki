[resultar](../wiki/Home) / fromThrowableAsync

# Function: fromThrowableAsync()

> **fromThrowableAsync**\<`A`, `T`, `E`\>(`fn`, `errorFn`?): (...`args`) => [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

Defined in: [result-async.ts:473](https://github.com/inaiat/resultar/blob/5caa9df4ac131a038a8cf00ddf06f3184ee68ed1/src/result-async.ts#L473)

Wraps a async function with a try catch, creating a new function with the same
arguments but returning `Ok` if successful, `Err` if the function throws

## Type Parameters

• **A** *extends* readonly `any`[]

• **T**

• **E**

## Parameters

### fn

(...`args`) => `Promise`\<`T`\>

function to wrap with ok on success or err on failure

### errorFn?

(`err`) => `E`

when an error is thrown, this will wrap the error result if provided

## Returns

`Function`

a new function that returns a `ResultAsync`

### Parameters

#### args

...`A`

### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

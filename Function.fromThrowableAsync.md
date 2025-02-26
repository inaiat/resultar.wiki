[resultar](../wiki/Home) / fromThrowableAsync

# Function: fromThrowableAsync()

> **fromThrowableAsync**\<`A`, `T`, `E`\>(`fn`, `errorFn`?): (...`args`) => [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

Defined in: [result-async.ts:467](https://github.com/inaiat/resultar/blob/0be9e1f0b10f944d4579a2d885fb6a78ebe84044/src/result-async.ts#L467)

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

[resultar](../wiki/Home) / fromThrowable

# Function: fromThrowable()

> **fromThrowable**\<`Fn`, `E`\>(`fn`, `errorFn`?): (...`args`) => [`Result`](../wiki/Class.Result)\<`ReturnType`\<`Fn`\>, `E`\>

Defined in: [result.ts:620](https://github.com/inaiat/resultar/blob/0be9e1f0b10f944d4579a2d885fb6a78ebe84044/src/result.ts#L620)

Wraps a function with a try catch, creating a new function with the same
arguments but returning `Ok` if successful, `Err` if the function throws

## Type Parameters

• **Fn** *extends* (...`args`) => `unknown`

• **E**

## Parameters

### fn

`Fn`

function to wrap with ok on success or err on failure

### errorFn?

(`e`) => `E`

when an error is thrown, this will wrap the error result if provided

## Returns

`Function`

### Parameters

#### args

...`Parameters`\<`Fn`\>

### Returns

[`Result`](../wiki/Class.Result)\<`ReturnType`\<`Fn`\>, `E`\>

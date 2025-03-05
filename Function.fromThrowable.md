[resultar](../wiki/Home) / fromThrowable

# Function: fromThrowable()

> **fromThrowable**\<`Fn`, `E`\>(`fn`, `errorFn`?): (...`args`) => [`Result`](../wiki/Class.Result)\<`ReturnType`\<`Fn`\>, `E`\>

Defined in: [result.ts:628](https://github.com/inaiat/resultar/blob/1e675570c6475b4c38b4c8260c72889fa9b750c5/src/result.ts#L628)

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

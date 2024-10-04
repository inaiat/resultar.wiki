[resultar](../wiki/Home) / fromThrowable

# Function: fromThrowable()

> **fromThrowable**\<`Fn`, `E`\>(`fn`, `errorFn`?): (...`args`) => [`Result`](../wiki/Class.Result)\<`ReturnType`\<`Fn`\>, `E`\>

Wraps a function with a try catch, creating a new function with the same
arguments but returning `Ok` if successful, `Err` if the function throws

## Type Parameters

• **Fn** *extends* (...`args`) => `unknown`

• **E**

## Parameters

• **fn**: `Fn`

function to wrap with ok on success or err on failure

• **errorFn?**

when an error is thrown, this will wrap the error result if provided

## Returns

`Function`

### Parameters

• ...**args**: `Parameters`\<`Fn`\>

### Returns

[`Result`](../wiki/Class.Result)\<`ReturnType`\<`Fn`\>, `E`\>

## Defined in

[result.ts:546](https://github.com/inaiat/resultar/blob/6a27262b51ff7c861bc70ad0a00f4c04ad2b262c/src/result.ts#L546)

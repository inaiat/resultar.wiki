[resultar](../wiki/Home) / fromThrowable

# Function: fromThrowable()

> **fromThrowable**\<`Fn`, `E`\>(`fn`, `errorFn`?): (...`args`) => [`Result`](../wiki/Class.Result)\<`ReturnType`\<`Fn`\>, `E`\>

Wraps a function with a try catch, creating a new function with the same
arguments but returning `Ok` if successful, `Err` if the function throws

## Type parameters

• **Fn** extends (...`args`) => `unknown`

• **E**

## Parameters

• **fn**: `Fn`

function to wrap with ok on success or err on failure

• **errorFn?**

when an error is thrown, this will wrap the error result if provided

## Returns

`Function`

> ### Parameters
>
> • ...**args**: `Parameters`\<`Fn`\>
>
> ### Returns
>
> [`Result`](../wiki/Class.Result)\<`ReturnType`\<`Fn`\>, `E`\>
>

## Source

[result.ts:446](https://github.com/inaiat/resultar/blob/c5e967cc8f8dd1ed227f8c2d91dfcd6e88d67ee0/src/result.ts#L446)

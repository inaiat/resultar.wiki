[resultar](../wiki/Home) / fromThrowableAsync

# Function: fromThrowableAsync()

> **fromThrowableAsync**\<`A`, `T`, `E`\>(`fn`, `errorFn`?): (...`args`) => [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

Wraps a async function with a try catch, creating a new function with the same
arguments but returning `Ok` if successful, `Err` if the function throws

## Type parameters

• **A** extends readonly `any`[]

• **T**

• **E**

## Parameters

• **fn**

function to wrap with ok on success or err on failure

• **errorFn?**

when an error is thrown, this will wrap the error result if provided

## Returns

`Function`

a new function that returns a `ResultAsync`

> ### Parameters
>
> • ...**args**: `A`
>
> ### Returns
>
> [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>
>

## Source

[result-async.ts:340](https://github.com/inaiat/resultar/blob/f169f40a43f9a6cc8aa957d7efed0ffeeb87bb96/src/result-async.ts#L340)

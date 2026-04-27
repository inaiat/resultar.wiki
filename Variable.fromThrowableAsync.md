[resultar](../wiki/Home) / fromThrowableAsync

# Variable: fromThrowableAsync

> `const` **fromThrowableAsync**: \<`A`, `T`, `E`\>(`fn`, `errorFn?`) => (...`args`) => [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\> = `ResultAsync.fromThrowable`

Defined in: [result-async.ts:738](https://github.com/inaiat/resultar/blob/e0d22be45788e11516c17bd49da8f49033aa17f7/src/result-async.ts#L738)

Wraps a async function with a try catch, creating a new function with the same
arguments but returning `Ok` if successful, `Err` if the function throws

## Type Parameters

### A

`A` *extends* readonly `unknown`[]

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

(...`args`) => [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

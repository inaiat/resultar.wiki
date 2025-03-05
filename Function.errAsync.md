[resultar](../wiki/Home) / errAsync

# Function: errAsync()

## Call Signature

> **errAsync**\<`T`, `E`\>(`err`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

Defined in: [result-async.ts:469](https://github.com/inaiat/resultar/blob/1e675570c6475b4c38b4c8260c72889fa9b750c5/src/result-async.ts#L469)

Returns a ResultAsync instance that is immediately resolved with a Result.err(error).

### Type Parameters

• **T** = `never`

• **E** = `unknown`

### Parameters

#### err

`E`

### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

A ResultAsync instance with the given error and value type T.

## Call Signature

> **errAsync**\<`T`, `E`\>(`err`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `void`\>

Defined in: [result-async.ts:469](https://github.com/inaiat/resultar/blob/1e675570c6475b4c38b4c8260c72889fa9b750c5/src/result-async.ts#L469)

Returns a ResultAsync instance that is immediately resolved with a Result.err(error).

### Type Parameters

• **T** = `never`

• **E** *extends* `void` = `void`

### Parameters

#### err

`void`

### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `void`\>

A ResultAsync instance with the given error and value type T.

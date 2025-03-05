[resultar](../wiki/Home) / okAsync

# Function: okAsync()

## Call Signature

> **okAsync**\<`T`, `E`\>(`value`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

Defined in: [result-async.ts:468](https://github.com/inaiat/resultar/blob/1e675570c6475b4c38b4c8260c72889fa9b750c5/src/result-async.ts#L468)

Returns a ResultAsync instance that is immediately resolved with a Result.ok(value).

### Type Parameters

• **T**

• **E** = `never`

### Parameters

#### value

`T`

The value to be wrapped in a Result.ok.

### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

A ResultAsync instance with the given value and error type E.

## Call Signature

> **okAsync**\<`T`, `E`\>(`value`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`void`, `E`\>

Defined in: [result-async.ts:468](https://github.com/inaiat/resultar/blob/1e675570c6475b4c38b4c8260c72889fa9b750c5/src/result-async.ts#L468)

Returns a ResultAsync instance that is immediately resolved with a Result.ok(value).

### Type Parameters

• **T** *extends* `void` = `void`

• **E** = `never`

### Parameters

#### value

`void`

The value to be wrapped in a Result.ok.

### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`void`, `E`\>

A ResultAsync instance with the given value and error type E.

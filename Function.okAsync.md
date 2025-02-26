[resultar](../wiki/Home) / okAsync

# Function: okAsync()

> **okAsync**\<`T`, `E`\>(`value`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

Defined in: [result-async.ts:462](https://github.com/inaiat/resultar/blob/4897de9753fe809148a5be9d5871d1d73a8e4c30/src/result-async.ts#L462)

Returns a ResultAsync instance that is immediately resolved with a Result.ok(value).

## Type Parameters

• **T**

• **E** = `never`

## Parameters

### value

`T`

The value to be wrapped in a Result.ok.

## Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

A ResultAsync instance with the given value and error type E.

[resultar](../wiki/Home) / unitAsync

# Variable: unitAsync

> `const` **unitAsync**: \<`E`\>() => [`ResultAsync`](../wiki/Class.ResultAsync)\<`undefined`, `E`\> = `ResultAsync.unitAsync`

Defined in: [result-async.ts:737](https://github.com/inaiat/resultar/blob/7e7e85d030aa9516e9cb5373ae8d3e4ec3fccc4b/src/result-async.ts#L737)

Returns a ResultAsync that is immediately resolved with a Result.ok(undefined) value.

## Type Parameters

### E

`E` = `never`

## Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`undefined`, `E`\>

A ResultAsync instance with undefined as the value type and E as the error type.

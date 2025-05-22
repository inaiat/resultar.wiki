[resultar](../wiki/Home) / unitAsync

# Variable: unitAsync()

> `const` **unitAsync**: \<`E`\>() => [`ResultAsync`](../wiki/Class.ResultAsync)\<`undefined`, `E`\> = `ResultAsync.unitAsync`

Defined in: [result-async.ts:476](https://github.com/inaiat/resultar/blob/3071e0b7d2974a529b8e46f5e415ad8d07136a6e/src/result-async.ts#L476)

Returns a ResultAsync that is immediately resolved with a Result.ok(undefined) value.

## Type Parameters

### E

`E` = `never`

## Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`undefined`, `E`\>

A ResultAsync instance with undefined as the value type and E as the error type.

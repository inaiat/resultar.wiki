[resultar](../wiki/Home) / unitAsync

# Variable: unitAsync

> `const` **unitAsync**: \<`E`\>() => [`ResultAsync`](../wiki/Class.ResultAsync)\<`undefined`, `E`\> = `ResultAsync.unitAsync`

Defined in: [result-async.ts:737](https://github.com/inaiat/resultar/blob/be56a8ae17285d45b06534fa9fa218f1da9d306f/src/result-async.ts#L737)

Returns a ResultAsync that is immediately resolved with a Result.ok(undefined) value.

## Type Parameters

### E

`E` = `never`

## Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`undefined`, `E`\>

A ResultAsync instance with undefined as the value type and E as the error type.

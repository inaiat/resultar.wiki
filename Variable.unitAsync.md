[resultar](../wiki/Home) / unitAsync

# Variable: unitAsync

> `const` **unitAsync**: \<`E`\>() => [`ResultAsync`](../wiki/Class.ResultAsync)\<`undefined`, `E`\> = `ResultAsync.unitAsync`

Defined in: [result-async.ts:737](https://github.com/inaiat/resultar/blob/e0d22be45788e11516c17bd49da8f49033aa17f7/src/result-async.ts#L737)

Returns a ResultAsync that is immediately resolved with a Result.ok(undefined) value.

## Type Parameters

### E

`E` = `never`

## Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`undefined`, `E`\>

A ResultAsync instance with undefined as the value type and E as the error type.

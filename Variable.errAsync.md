[resultar](../wiki/Home) / errAsync

# Variable: errAsync

> `const` **errAsync**: \{\<`T`, `E`\>(`err`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>; \<`T`\>(`err`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `void`\>; \} = `ResultAsync.errAsync`

Defined in: [result-async.ts:734](https://github.com/inaiat/resultar/blob/e0d22be45788e11516c17bd49da8f49033aa17f7/src/result-async.ts#L734)

## Call Signature

> \<`T`, `E`\>(`err`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

Returns a ResultAsync instance that is immediately resolved with a Result.err(error).

### Type Parameters

#### T

`T` = `never`

#### E

`E` = `unknown`

### Parameters

#### err

`E`

### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

A ResultAsync instance with the given error and value type T.

## Call Signature

> \<`T`\>(`err`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `void`\>

Returns a ResultAsync instance that is immediately resolved with a Result.err(error).

### Type Parameters

#### T

`T` = `never`

### Parameters

#### err

`void`

### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `void`\>

A ResultAsync instance with the given error and value type T.

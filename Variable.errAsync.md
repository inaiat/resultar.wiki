[resultar](../wiki/Home) / errAsync

# Variable: errAsync()

> `const` **errAsync**: \{\<`T`, `E`\>(`err`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>; \<`T`, `E`\>(`err`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `void`\>; \} = `ResultAsync.errAsync`

Defined in: [result-async.ts:473](https://github.com/inaiat/resultar/blob/3071e0b7d2974a529b8e46f5e415ad8d07136a6e/src/result-async.ts#L473)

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

> \<`T`, `E`\>(`err`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `void`\>

Returns a ResultAsync instance that is immediately resolved with a Result.err(error).

### Type Parameters

#### T

`T` = `never`

#### E

`E` *extends* `void` = `void`

### Parameters

#### err

`void`

### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `void`\>

A ResultAsync instance with the given error and value type T.

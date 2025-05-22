[resultar](../wiki/Home) / okAsync

# Variable: okAsync()

> `const` **okAsync**: \{\<`T`, `E`\>(`value`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>; \<`T`, `E`\>(`value`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`void`, `E`\>; \} = `ResultAsync.okAsync`

Defined in: [result-async.ts:472](https://github.com/inaiat/resultar/blob/3071e0b7d2974a529b8e46f5e415ad8d07136a6e/src/result-async.ts#L472)

## Call Signature

> \<`T`, `E`\>(`value`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

Returns a ResultAsync instance that is immediately resolved with a Result.ok(value).

### Type Parameters

#### T

`T`

#### E

`E` = `never`

### Parameters

#### value

`T`

The value to be wrapped in a Result.ok.

### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

A ResultAsync instance with the given value and error type E.

## Call Signature

> \<`T`, `E`\>(`value`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`void`, `E`\>

Returns a ResultAsync instance that is immediately resolved with a Result.ok(value).

### Type Parameters

#### T

`T` *extends* `void` = `void`

#### E

`E` = `never`

### Parameters

#### value

`void`

The value to be wrapped in a Result.ok.

### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`void`, `E`\>

A ResultAsync instance with the given value and error type E.

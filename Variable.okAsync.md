[resultar](../wiki/Home) / okAsync

# Variable: okAsync

> `const` **okAsync**: \{\<`T`, `E`\>(`value`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>; \<`E`\>(`value`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`void`, `E`\>; \} = `ResultAsync.okAsync`

Defined in: [result-async.ts:733](https://github.com/inaiat/resultar/blob/7e7e85d030aa9516e9cb5373ae8d3e4ec3fccc4b/src/result-async.ts#L733)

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

> \<`E`\>(`value`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`void`, `E`\>

Returns a ResultAsync instance that is immediately resolved with a Result.ok(value).

### Type Parameters

#### E

`E` = `never`

### Parameters

#### value

`void`

The value to be wrapped in a Result.ok.

### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`void`, `E`\>

A ResultAsync instance with the given value and error type E.

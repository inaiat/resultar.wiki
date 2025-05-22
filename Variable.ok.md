[resultar](../wiki/Home) / ok

# Variable: ok()

> `const` **ok**: \{\<`T`, `E`\>(`value`): [`Result`](../wiki/Class.Result)\<`T`, `E`\>; \<`T`, `E`\>(`value`): [`Result`](../wiki/Class.Result)\<`void`, `E`\>; \} = `Result.ok`

Defined in: [result.ts:626](https://github.com/inaiat/resultar/blob/3071e0b7d2974a529b8e46f5e415ad8d07136a6e/src/result.ts#L626)

## Call Signature

> \<`T`, `E`\>(`value`): [`Result`](../wiki/Class.Result)\<`T`, `E`\>

Creates a new `Result` instance representing a successful operation.

### Type Parameters

#### T

`T`

#### E

`E` = `never`

### Parameters

#### value

`T`

The value to be wrapped in the `Result` instance.

### Returns

[`Result`](../wiki/Class.Result)\<`T`, `E`\>

A new `Result` instance with the provided value.

## Call Signature

> \<`T`, `E`\>(`value`): [`Result`](../wiki/Class.Result)\<`void`, `E`\>

Creates a new `Result` instance representing a successful operation.

### Type Parameters

#### T

`T` *extends* `void` = `void`

#### E

`E` = `never`

### Parameters

#### value

`void`

The value to be wrapped in the `Result` instance.

### Returns

[`Result`](../wiki/Class.Result)\<`void`, `E`\>

A new `Result` instance with the provided value.

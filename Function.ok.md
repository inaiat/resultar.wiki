[resultar](../wiki/Home) / ok

# Function: ok()

## Call Signature

> **ok**\<`T`, `E`\>(`value`): [`Result`](../wiki/Class.Result)\<`T`, `E`\>

Defined in: [result.ts:626](https://github.com/inaiat/resultar/blob/5caa9df4ac131a038a8cf00ddf06f3184ee68ed1/src/result.ts#L626)

Creates a new `Result` instance representing a successful operation.

### Type Parameters

• **T**

• **E** = `never`

### Parameters

#### value

`T`

The value to be wrapped in the `Result` instance.

### Returns

[`Result`](../wiki/Class.Result)\<`T`, `E`\>

A new `Result` instance with the provided value.

## Call Signature

> **ok**\<`T`, `E`\>(`value`): [`Result`](../wiki/Class.Result)\<`void`, `E`\>

Defined in: [result.ts:626](https://github.com/inaiat/resultar/blob/5caa9df4ac131a038a8cf00ddf06f3184ee68ed1/src/result.ts#L626)

Creates a new `Result` instance representing a successful operation.

### Type Parameters

• **T** *extends* `void` = `void`

• **E** = `never`

### Parameters

#### value

`void`

The value to be wrapped in the `Result` instance.

### Returns

[`Result`](../wiki/Class.Result)\<`void`, `E`\>

A new `Result` instance with the provided value.

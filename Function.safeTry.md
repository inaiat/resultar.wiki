[resultar](../wiki/Home) / safeTry

# Function: safeTry()

## Call Signature

> **safeTry**\<`T`, `E`\>(`body`): [`Result`](../wiki/Class.Result)\<`T`, `E`\>

Defined in: [result.ts:568](https://github.com/inaiat/resultar/blob/4897de9753fe809148a5be9d5871d1d73a8e4c30/src/result.ts#L568)

Evaluates the given generator to a Result returned or an Err yielded from it,
whichever comes first.

This function, in combination with `Result.safeUnwrap()`, is intended to emulate
Rust's ? operator.
See `/tests/safeTry.test.ts` for examples.

### Type Parameters

• **T**

• **E**

### Parameters

#### body

() => `Generator`\<[`Result`](../wiki/Class.Result)\<`never`, `E`\>, [`Result`](../wiki/Class.Result)\<`T`, `E`\>\>

What is evaluated. In body, `yield* result.safeUnwrap()` works as
Rust's `result?` expression.

### Returns

[`Result`](../wiki/Class.Result)\<`T`, `E`\>

The first occurence of either an yielded Err or a returned Result.

## Call Signature

> **safeTry**\<`YieldErr`, `GeneratorReturnResult`\>(`body`): [`Result`](../wiki/Class.Result)\<`InferOkTypes`\<`GeneratorReturnResult`\>, `InferErrTypes`\<`YieldErr`\> \| `InferErrTypes`\<`GeneratorReturnResult`\>\>

Defined in: [result.ts:571](https://github.com/inaiat/resultar/blob/4897de9753fe809148a5be9d5871d1d73a8e4c30/src/result.ts#L571)

Evaluates the given generator to a Result returned or an Err yielded from it,
whichever comes first.

This function, in combination with `Result.safeUnwrap()`, is intended to emulate
Rust's ? operator.
See `/tests/safeTry.test.ts` for examples.

### Type Parameters

• **YieldErr** *extends* [`Result`](../wiki/Class.Result)\<`never`, `unknown`\>

• **GeneratorReturnResult** *extends* [`Result`](../wiki/Class.Result)\<`unknown`, `unknown`\>

### Parameters

#### body

() => `Generator`\<`YieldErr`, `GeneratorReturnResult`\>

What is evaluated. In body, `yield* result.safeUnwrap()` works as
Rust's `result?` expression.

### Returns

[`Result`](../wiki/Class.Result)\<`InferOkTypes`\<`GeneratorReturnResult`\>, `InferErrTypes`\<`YieldErr`\> \| `InferErrTypes`\<`GeneratorReturnResult`\>\>

The first occurence of either an yielded Err or a returned Result.

## Call Signature

> **safeTry**\<`T`, `E`\>(`body`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

Defined in: [result.ts:593](https://github.com/inaiat/resultar/blob/4897de9753fe809148a5be9d5871d1d73a8e4c30/src/result.ts#L593)

Evaluates the given generator to a Result returned or an Err yielded from it,
whichever comes first.

This function, in combination with `Result.safeUnwrap()`, is intended to emulate
Rust's ? operator.
See `/tests/safeTry.test.ts` for examples.

### Type Parameters

• **T**

• **E**

### Parameters

#### body

() => `AsyncGenerator`\<[`Result`](../wiki/Class.Result)\<`never`, `E`\>, [`Result`](../wiki/Class.Result)\<`T`, `E`\>\>

What is evaluated. In body, `yield* result.safeUnwrap()` and
`yield* resultAsync.safeUnwrap()` work as Rust's `result?` expression.

### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

The first occurence of either an yielded Err or a returned Result.

## Call Signature

> **safeTry**\<`YieldErr`, `GeneratorReturnResult`\>(`body`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`InferOkTypes`\<`GeneratorReturnResult`\>, `InferErrTypes`\<`YieldErr`\> \| `InferErrTypes`\<`GeneratorReturnResult`\>\>

Defined in: [result.ts:596](https://github.com/inaiat/resultar/blob/4897de9753fe809148a5be9d5871d1d73a8e4c30/src/result.ts#L596)

Evaluates the given generator to a Result returned or an Err yielded from it,
whichever comes first.

This function, in combination with `Result.safeUnwrap()`, is intended to emulate
Rust's ? operator.
See `/tests/safeTry.test.ts` for examples.

### Type Parameters

• **YieldErr** *extends* [`Result`](../wiki/Class.Result)\<`never`, `unknown`\>

• **GeneratorReturnResult** *extends* [`Result`](../wiki/Class.Result)\<`unknown`, `unknown`\>

### Parameters

#### body

() => `AsyncGenerator`\<`YieldErr`, `GeneratorReturnResult`\>

What is evaluated. In body, `yield* result.safeUnwrap()` works as
Rust's `result?` expression.

### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`InferOkTypes`\<`GeneratorReturnResult`\>, `InferErrTypes`\<`YieldErr`\> \| `InferErrTypes`\<`GeneratorReturnResult`\>\>

The first occurence of either an yielded Err or a returned Result.

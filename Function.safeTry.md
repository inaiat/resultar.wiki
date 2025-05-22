[resultar](../wiki/Home) / safeTry

# Function: safeTry()

## Call Signature

> **safeTry**\<`T`, `E`\>(`body`): [`Result`](../wiki/Class.Result)\<`T`, `E`\>

Defined in: [result.ts:576](https://github.com/inaiat/resultar/blob/3071e0b7d2974a529b8e46f5e415ad8d07136a6e/src/result.ts#L576)

Evaluates the given generator to a Result returned or an Err yielded from it,
whichever comes first.

This function, in combination with `Result.safeUnwrap()`, is intended to emulate
Rust's ? operator.
See `/tests/safeTry.test.ts` for examples.

### Type Parameters

#### T

`T`

#### E

`E`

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

Defined in: [result.ts:579](https://github.com/inaiat/resultar/blob/3071e0b7d2974a529b8e46f5e415ad8d07136a6e/src/result.ts#L579)

Evaluates the given generator to a Result returned or an Err yielded from it,
whichever comes first.

This function, in combination with `Result.safeUnwrap()`, is intended to emulate
Rust's ? operator.
See `/tests/safeTry.test.ts` for examples.

### Type Parameters

#### YieldErr

`YieldErr` *extends* [`Result`](../wiki/Class.Result)\<`never`, `unknown`\>

#### GeneratorReturnResult

`GeneratorReturnResult` *extends* [`Result`](../wiki/Class.Result)\<`unknown`, `unknown`\>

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

Defined in: [result.ts:601](https://github.com/inaiat/resultar/blob/3071e0b7d2974a529b8e46f5e415ad8d07136a6e/src/result.ts#L601)

Evaluates the given generator to a Result returned or an Err yielded from it,
whichever comes first.

This function, in combination with `Result.safeUnwrap()`, is intended to emulate
Rust's ? operator.
See `/tests/safeTry.test.ts` for examples.

### Type Parameters

#### T

`T`

#### E

`E`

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

Defined in: [result.ts:604](https://github.com/inaiat/resultar/blob/3071e0b7d2974a529b8e46f5e415ad8d07136a6e/src/result.ts#L604)

Evaluates the given generator to a Result returned or an Err yielded from it,
whichever comes first.

This function, in combination with `Result.safeUnwrap()`, is intended to emulate
Rust's ? operator.
See `/tests/safeTry.test.ts` for examples.

### Type Parameters

#### YieldErr

`YieldErr` *extends* [`Result`](../wiki/Class.Result)\<`never`, `unknown`\>

#### GeneratorReturnResult

`GeneratorReturnResult` *extends* [`Result`](../wiki/Class.Result)\<`unknown`, `unknown`\>

### Parameters

#### body

() => `AsyncGenerator`\<`YieldErr`, `GeneratorReturnResult`\>

What is evaluated. In body, `yield* result.safeUnwrap()` works as
Rust's `result?` expression.

### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`InferOkTypes`\<`GeneratorReturnResult`\>, `InferErrTypes`\<`YieldErr`\> \| `InferErrTypes`\<`GeneratorReturnResult`\>\>

The first occurence of either an yielded Err or a returned Result.

[resultar](../wiki/Home) / safeTry

# Function: safeTry()

## Call Signature

> **safeTry**\<`T`, `E`\>(`body`): [`Result`](../wiki/TypeAlias.Result)\<`T`, `E`\>

Defined in: [result.ts:796](https://github.com/inaiat/resultar/blob/be56a8ae17285d45b06534fa9fa218f1da9d306f/src/result.ts#L796)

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

() => `Generator`\<[`Result`](../wiki/TypeAlias.Result)\<`never`, `E`\>, [`Result`](../wiki/TypeAlias.Result)\<`T`, `E`\>\>

What is evaluated. In body, `yield* result.safeUnwrap()` works as
Rust's `result?` expression.

### Returns

[`Result`](../wiki/TypeAlias.Result)\<`T`, `E`\>

The first occurence of either an yielded Err or a returned Result.

## Call Signature

> **safeTry**\<`YieldErr`, `GeneratorReturnResult`\>(`body`): [`Result`](../wiki/TypeAlias.Result)\<`InferOkTypes`\<`GeneratorReturnResult`\>, `InferErrTypes`\<`YieldErr`\> \| `InferErrTypes`\<`GeneratorReturnResult`\>\>

Defined in: [result.ts:797](https://github.com/inaiat/resultar/blob/be56a8ae17285d45b06534fa9fa218f1da9d306f/src/result.ts#L797)

Evaluates the given generator to a Result returned or an Err yielded from it,
whichever comes first.

This function, in combination with `Result.safeUnwrap()`, is intended to emulate
Rust's ? operator.
See `/tests/safeTry.test.ts` for examples.

### Type Parameters

#### YieldErr

`YieldErr` *extends* [`Result`](../wiki/TypeAlias.Result)\<`never`, `unknown`\>

#### GeneratorReturnResult

`GeneratorReturnResult` *extends* [`Result`](../wiki/TypeAlias.Result)\<`unknown`, `unknown`\>

### Parameters

#### body

() => `Generator`\<`YieldErr`, `GeneratorReturnResult`\>

What is evaluated. In body, `yield* result.safeUnwrap()` works as
Rust's `result?` expression.

### Returns

[`Result`](../wiki/TypeAlias.Result)\<`InferOkTypes`\<`GeneratorReturnResult`\>, `InferErrTypes`\<`YieldErr`\> \| `InferErrTypes`\<`GeneratorReturnResult`\>\>

The first occurence of either an yielded Err or a returned Result.

## Call Signature

> **safeTry**\<`T`, `E`\>(`body`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

Defined in: [result.ts:819](https://github.com/inaiat/resultar/blob/be56a8ae17285d45b06534fa9fa218f1da9d306f/src/result.ts#L819)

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

() => `AsyncGenerator`\<[`Result`](../wiki/TypeAlias.Result)\<`never`, `E`\>, [`Result`](../wiki/TypeAlias.Result)\<`T`, `E`\>\>

What is evaluated. In body, `yield* result.safeUnwrap()` and
`yield* resultAsync.safeUnwrap()` work as Rust's `result?` expression.

### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

The first occurence of either an yielded Err or a returned Result.

## Call Signature

> **safeTry**\<`YieldErr`, `GeneratorReturnResult`\>(`body`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`InferOkTypes`\<`GeneratorReturnResult`\>, `InferErrTypes`\<`YieldErr`\> \| `InferErrTypes`\<`GeneratorReturnResult`\>\>

Defined in: [result.ts:822](https://github.com/inaiat/resultar/blob/be56a8ae17285d45b06534fa9fa218f1da9d306f/src/result.ts#L822)

Evaluates the given generator to a Result returned or an Err yielded from it,
whichever comes first.

This function, in combination with `Result.safeUnwrap()`, is intended to emulate
Rust's ? operator.
See `/tests/safeTry.test.ts` for examples.

### Type Parameters

#### YieldErr

`YieldErr` *extends* [`Result`](../wiki/TypeAlias.Result)\<`never`, `unknown`\>

#### GeneratorReturnResult

`GeneratorReturnResult` *extends* [`Result`](../wiki/TypeAlias.Result)\<`unknown`, `unknown`\>

### Parameters

#### body

() => `AsyncGenerator`\<`YieldErr`, `GeneratorReturnResult`\>

What is evaluated. In body, `yield* result.safeUnwrap()` works as
Rust's `result?` expression.

### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`InferOkTypes`\<`GeneratorReturnResult`\>, `InferErrTypes`\<`YieldErr`\> \| `InferErrTypes`\<`GeneratorReturnResult`\>\>

The first occurence of either an yielded Err or a returned Result.

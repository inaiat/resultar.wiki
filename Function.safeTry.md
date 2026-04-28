[resultar](../wiki/Home) / safeTry

# Function: safeTry()

## Call Signature

> **safeTry**\<`T`, `E`\>(`body`): [`Result`](../wiki/TypeAlias.Result)\<`T`, `E`\>

Defined in: [result.ts:818](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L818)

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

Defined in: [result.ts:819](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L819)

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

Defined in: [result.ts:841](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L841)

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

What is evaluated. In body, `yield* result.safeUnwrap()`,
`yield* result`, and `yield* resultAsync` work as Rust's `result?` expression.

### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

The first occurence of either an yielded Err or a returned Result.

## Call Signature

> **safeTry**\<`YieldErr`, `GeneratorReturnResult`\>(`body`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`InferOkTypes`\<`GeneratorReturnResult`\>, `InferErrTypes`\<`YieldErr`\> \| `InferErrTypes`\<`GeneratorReturnResult`\>\>

Defined in: [result.ts:844](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L844)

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

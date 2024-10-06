[resultar](../wiki/Home) / safeTry

# Function: safeTry()

## safeTry(body)

> **safeTry**\<`T`, `E`\>(`body`): [`Result`](../wiki/Class.Result)\<`T`, `E`\>

Evaluates the given generator to a Result returned or an Err yielded from it,
whichever comes first.

This function, in combination with `Result.safeUnwrap()`, is intended to emulate
Rust's ? operator.
See `/tests/safeTry.test.ts` for examples.

### Type Parameters

• **T**

• **E**

### Parameters

• **body**

What is evaluated. In body, `yield* result.safeUnwrap()` works as
Rust's `result?` expression.

### Returns

[`Result`](../wiki/Class.Result)\<`T`, `E`\>

The first occurence of either an yielded Err or a returned Result.

### Defined in

[result.ts:502](https://github.com/inaiat/resultar/blob/5f0c68b6c2f8089b0b1790ca6fd0910ef436295c/src/result.ts#L502)

## safeTry(body)

> **safeTry**\<`YieldErr`, `GeneratorReturnResult`\>(`body`): [`Result`](../wiki/Class.Result)\<`InferOkTypes`\<`GeneratorReturnResult`\>, `InferErrTypes`\<`YieldErr`\> \| `InferErrTypes`\<`GeneratorReturnResult`\>\>

### Type Parameters

• **YieldErr** *extends* [`Result`](../wiki/Class.Result)\<`never`, `unknown`\>

• **GeneratorReturnResult** *extends* [`Result`](../wiki/Class.Result)\<`unknown`, `unknown`\>

### Parameters

• **body**

### Returns

[`Result`](../wiki/Class.Result)\<`InferOkTypes`\<`GeneratorReturnResult`\>, `InferErrTypes`\<`YieldErr`\> \| `InferErrTypes`\<`GeneratorReturnResult`\>\>

### Defined in

[result.ts:503](https://github.com/inaiat/resultar/blob/5f0c68b6c2f8089b0b1790ca6fd0910ef436295c/src/result.ts#L503)

## safeTry(body)

> **safeTry**\<`T`, `E`\>(`body`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

Evaluates the given generator to a Result returned or an Err yielded from it,
whichever comes first.

This function, in combination with `Result.safeUnwrap()`, is intended to emulate
Rust's ? operator.
See `/tests/safeTry.test.ts` for examples.

### Type Parameters

• **T**

• **E**

### Parameters

• **body**

What is evaluated. In body, `yield* result.safeUnwrap()` and
`yield* resultAsync.safeUnwrap()` work as Rust's `result?` expression.

### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

The first occurence of either an yielded Err or a returned Result.

### Defined in

[result.ts:525](https://github.com/inaiat/resultar/blob/5f0c68b6c2f8089b0b1790ca6fd0910ef436295c/src/result.ts#L525)

## safeTry(body)

> **safeTry**\<`YieldErr`, `GeneratorReturnResult`\>(`body`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`InferOkTypes`\<`GeneratorReturnResult`\>, `InferErrTypes`\<`YieldErr`\> \| `InferErrTypes`\<`GeneratorReturnResult`\>\>

### Type Parameters

• **YieldErr** *extends* [`Result`](../wiki/Class.Result)\<`never`, `unknown`\>

• **GeneratorReturnResult** *extends* [`Result`](../wiki/Class.Result)\<`unknown`, `unknown`\>

### Parameters

• **body**

### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`InferOkTypes`\<`GeneratorReturnResult`\>, `InferErrTypes`\<`YieldErr`\> \| `InferErrTypes`\<`GeneratorReturnResult`\>\>

### Defined in

[result.ts:528](https://github.com/inaiat/resultar/blob/5f0c68b6c2f8089b0b1790ca6fd0910ef436295c/src/result.ts#L528)

[resultar](../wiki/Home) / safeTry

# Function: safeTry()

## safeTry(body)

> **safeTry**\<`T`, `E`\>(`body`): [`Result`](../wiki/Class.Result)\<`T`, `E`\>

Evaluates the given generator to a Result returned or an Err yielded from it,
whichever comes first.

This function, in combination with `Result.safeUnwrap()`, is intended to emulate
Rust's ? operator.
See `/tests/safeTry.test.ts` for examples.

### Type parameters

• **T**

• **E**

### Parameters

• **body**

What is evaluated. In body, `yield* result.safeUnwrap()` works as
Rust's `result?` expression.

### Returns

[`Result`](../wiki/Class.Result)\<`T`, `E`\>

The first occurence of either an yielded Err or a returned Result.

### Source

[result.ts:448](https://github.com/inaiat/resultar/blob/3eebd1d3875783ff1f972f8bfac9d810a18d479e/src/result.ts#L448)

## safeTry(body)

> **safeTry**\<`T`, `E`\>(`body`): `Promise`\<[`Result`](../wiki/Class.Result)\<`T`, `E`\>\>

Evaluates the given generator to a Result returned or an Err yielded from it,
whichever comes first.

This function, in combination with `Result.safeUnwrap()`, is intended to emulate
Rust's ? operator.
See `/tests/safeTry.test.ts` for examples.

### Type parameters

• **T**

• **E**

### Parameters

• **body**

What is evaluated. In body, `yield* result.safeUnwrap()` and
`yield* resultAsync.safeUnwrap()` work as Rust's `result?` expression.

### Returns

`Promise`\<[`Result`](../wiki/Class.Result)\<`T`, `E`\>\>

The first occurence of either an yielded Err or a returned Result.

### Source

[result.ts:464](https://github.com/inaiat/resultar/blob/3eebd1d3875783ff1f972f8bfac9d810a18d479e/src/result.ts#L464)

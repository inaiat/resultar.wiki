[resultar](../wiki/Home) / safeTryAsync

# Function: safeTryAsync()

> **safeTryAsync**\<`T`, `E`\>(`body`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

Evaluates the given generator to a Result returned or an Err yielded from it,
whichever comes first.

This function, in combination with `Result.safeUnwrap()`, is intended to emulate
Rust's ? operator.
See `/tests/safeTry.test.ts` for examples.

## Type parameters

• **T**

• **E**

## Parameters

• **body**

What is evaluated. In body, `yield* result.safeUnwrap()` works as
Rust's `result?` expression.

## Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

The first occurence of either an yielded Err or a returned `ResultAsync`.

## Source

[result-async.ts:403](https://github.com/inaiat/resultar/blob/ccf540ad8d625dbc0db78e03ed51278113d8c446/src/result-async.ts#L403)

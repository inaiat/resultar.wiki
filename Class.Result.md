[resultar](../wiki/Home) / Result

# Class: Result\<T, E\>

Defined in: [result.ts:76](https://github.com/inaiat/resultar/blob/5caa9df4ac131a038a8cf00ddf06f3184ee68ed1/src/result.ts#L76)

A `Result` is a type that represents either success (`Ok`) or failure (`Err`).
It is often used to replace exceptions or `null` returns.
`Result` is often used to handle errors in a functional way.
The `Result` type is often used to handle errors in a functional way.

## Type Parameters

• **T**

• **E**

## Implements

- `Resultable`\<`T`, `E`\>

## Properties

### error

> `readonly` **error**: `E`

Defined in: [result.ts:194](https://github.com/inaiat/resultar/blob/5caa9df4ac131a038a8cf00ddf06f3184ee68ed1/src/result.ts#L194)

#### Implementation of

`Resultable.error`

***

### value

> `readonly` **value**: `T`

Defined in: [result.ts:193](https://github.com/inaiat/resultar/blob/5caa9df4ac131a038a8cf00ddf06f3184ee68ed1/src/result.ts#L193)

#### Implementation of

`Resultable.value`

## Methods

### \_unsafeUnwrap()

> **\_unsafeUnwrap**(`config`?): `T`

Defined in: [result.ts:464](https://github.com/inaiat/resultar/blob/5caa9df4ac131a038a8cf00ddf06f3184ee68ed1/src/result.ts#L464)

**This method is unsafe, and should only be used in a test environments**

Takes a `Result<T, E>` and returns a `T` when the result is an `Ok`, otherwise it throws a custom object.

#### Parameters

##### config?

`ErrorConfig`

#### Returns

`T`

#### Implementation of

`Resultable._unsafeUnwrap`

***

### \_unsafeUnwrapErr()

> **\_unsafeUnwrapErr**(`config`?): `E`

Defined in: [result.ts:480](https://github.com/inaiat/resultar/blob/5caa9df4ac131a038a8cf00ddf06f3184ee68ed1/src/result.ts#L480)

**This method is unsafe, and should only be used in a test environments**

takes a `Result<T, E>` and returns a `E` when the result is an `Err`,
otherwise it throws a custom object.

#### Parameters

##### config?

`ErrorConfig`

#### Returns

`E`

#### Implementation of

`Resultable._unsafeUnwrapErr`

***

### \[iterator\]()

> **\[iterator\]**(): `Generator`\<[`Result`](../wiki/Class.Result)\<`never`, `E`\>, `T`\>

Defined in: [result.ts:492](https://github.com/inaiat/resultar/blob/5caa9df4ac131a038a8cf00ddf06f3184ee68ed1/src/result.ts#L492)

#### Returns

`Generator`\<[`Result`](../wiki/Class.Result)\<`never`, `E`\>, `T`\>

***

### andThen()

> **andThen**\<`X`, `Y`\>(`f`): [`Result`](../wiki/Class.Result)\<`X`, `E` \| `Y`\>

Defined in: [result.ts:268](https://github.com/inaiat/resultar/blob/5caa9df4ac131a038a8cf00ddf06f3184ee68ed1/src/result.ts#L268)

Similar to `map` Except you must return a new `Result`.

This is useful for when you need to do a subsequent computation using the
inner `T` value, but that computation might fail.
Additionally, `andThen` is really useful as a tool to flatten a
`Result<Result<A, E2>, E1>` into a `Result<A, E2>` (see example below).

#### Type Parameters

• **X**

• **Y**

#### Parameters

##### f

(`t`) => [`Result`](../wiki/Class.Result)\<`X`, `Y`\>

The function to apply to the current value

#### Returns

[`Result`](../wiki/Class.Result)\<`X`, `E` \| `Y`\>

***

### asyncAndThen()

> **asyncAndThen**\<`X`, `Y`\>(`f`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`X`, `E` \| `Y`\>

Defined in: [result.ts:328](https://github.com/inaiat/resultar/blob/5caa9df4ac131a038a8cf00ddf06f3184ee68ed1/src/result.ts#L328)

Similar to `map` Except you must return a new `Result`.

This is useful for when you need to do a subsequent async computation using
the inner `T` value, but that computation might fail. Must return a ResultAsync

#### Type Parameters

• **X**

• **Y**

#### Parameters

##### f

(`t`) => [`ResultAsync`](../wiki/Class.ResultAsync)\<`X`, `Y`\>

The function that returns a `ResultAsync` to apply to the current
value

#### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`X`, `E` \| `Y`\>

***

### asyncMap()

> **asyncMap**\<`X`\>(`f`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`X`, `E`\>

Defined in: [result.ts:344](https://github.com/inaiat/resultar/blob/5caa9df4ac131a038a8cf00ddf06f3184ee68ed1/src/result.ts#L344)

Maps a `Result<T, E>` to `ResultAsync<U, E>`
by applying an async function to a contained `Ok` value, leaving an `Err`
value untouched.

#### Type Parameters

• **X**

#### Parameters

##### f

(`t`) => `Promise`\<`X`\>

An async function to apply an `OK` value

#### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`X`, `E`\>

***

### finally()

> **finally**\<`X`, `Y`\>(`f`): `DisposableResult`\<`X`, `Y`\>

Defined in: [result.ts:436](https://github.com/inaiat/resultar/blob/5caa9df4ac131a038a8cf00ddf06f3184ee68ed1/src/result.ts#L436)

This method is used to clean up and release any resources that the `Result`

#### Type Parameters

• **X** = `T`

• **Y** = `E`

#### Parameters

##### f

(`value`, `error`) => `void`

The function that will be called to clean up the resources

#### Returns

`DisposableResult`\<`X`, `Y`\>

***

### if()

> **if**(`fCondition`): `object`

Defined in: [result.ts:276](https://github.com/inaiat/resultar/blob/5caa9df4ac131a038a8cf00ddf06f3184ee68ed1/src/result.ts#L276)

#### Parameters

##### fCondition

(`t`) => `boolean`

#### Returns

`object`

##### true()

> **true**: \<`X1`, `Y1`\>(`fTrue`) => `object`

###### Type Parameters

• **X1**

• **Y1**

###### Parameters

###### fTrue

(`t`) => [`Result`](../wiki/Class.Result)\<`X1`, `Y1`\>

###### Returns

`object`

###### false()

> **false**: \<`X2`, `Y2`\>(`fFalse`) => [`Result`](../wiki/Class.Result)\<`X1` \| `X2`, `E` \| `Y1` \| `Y2`\>

###### Type Parameters

• **X2**

• **Y2**

###### Parameters

###### fFalse

(`t`) => [`Result`](../wiki/Class.Result)\<`X2`, `Y2`\>

###### Returns

[`Result`](../wiki/Class.Result)\<`X1` \| `X2`, `E` \| `Y1` \| `Y2`\>

***

### isErr()

> **isErr**(): `boolean`

Defined in: [result.ts:220](https://github.com/inaiat/resultar/blob/5caa9df4ac131a038a8cf00ddf06f3184ee68ed1/src/result.ts#L220)

Used to check if a `Result` is an `Err`

#### Returns

`boolean`

`true` if the result is an `Err` variant of Result

#### Implementation of

`Resultable.isErr`

***

### isOk()

> **isOk**(): `boolean`

Defined in: [result.ts:211](https://github.com/inaiat/resultar/blob/5caa9df4ac131a038a8cf00ddf06f3184ee68ed1/src/result.ts#L211)

Used to check if a `Result` is an `OK`

#### Returns

`boolean`

`true` if the result is an `OK` variant of Result

#### Implementation of

`Resultable.isOk`

***

### log()

> **log**(`fn`): `this`

Defined in: [result.ts:392](https://github.com/inaiat/resultar/blob/5caa9df4ac131a038a8cf00ddf06f3184ee68ed1/src/result.ts#L392)

Performs a side effect for the `Ok` or `Err` variant of `Result`.

#### Parameters

##### fn

(`t`?, `e`?) => `void`

The function to apply an `OK` value

#### Returns

`this`

the result of applying `f` or an `Err` untouched

***

### map()

> **map**\<`X`\>(`f`): [`Result`](../wiki/Class.Result)\<`X`, `E`\>

Defined in: [result.ts:232](https://github.com/inaiat/resultar/blob/5caa9df4ac131a038a8cf00ddf06f3184ee68ed1/src/result.ts#L232)

Maps a `Result<T, E>` to `Result<U, E>`
by applying a function to a contained `Ok` value, leaving an `Err` value
untouched.

#### Type Parameters

• **X**

#### Parameters

##### f

(`t`) => `X`

The function to apply an `OK` value

#### Returns

[`Result`](../wiki/Class.Result)\<`X`, `E`\>

the result of applying `f` or an `Err` untouched

***

### mapErr()

> **mapErr**\<`X`\>(`fn`): [`Result`](../wiki/Class.Result)\<`T`, `X`\>

Defined in: [result.ts:250](https://github.com/inaiat/resultar/blob/5caa9df4ac131a038a8cf00ddf06f3184ee68ed1/src/result.ts#L250)

Maps a `Result<T, E>` to `Result<T, F>` by applying a function to a
contained `Err` value, leaving an `Ok` value untouched.

This function can be used to pass through a successful result while
handling an error.

#### Type Parameters

• **X**

#### Parameters

##### fn

(`t`) => `X`

#### Returns

[`Result`](../wiki/Class.Result)\<`T`, `X`\>

***

### match()

> **match**\<`A`, `B`\>(`fnOk`, `fnErr`): `A` \| `B`

Defined in: [result.ts:378](https://github.com/inaiat/resultar/blob/5caa9df4ac131a038a8cf00ddf06f3184ee68ed1/src/result.ts#L378)

Given 2 functions (one for the `Ok` variant and one for the `Err` variant)
execute the function that matches the `Result` variant.

Match callbacks do not necessitate to return a `Result`, however you can
return a `Result` if you want to.

`match` is like chaining `map` and `mapErr`, with the distinction that
with `match` both functions must have the same return type.

#### Type Parameters

• **A**

• **B** = `A`

#### Parameters

##### fnOk

(`t`) => `A`

##### fnErr

(`e`) => `B`

#### Returns

`A` \| `B`

***

### orElse()

> **orElse**\<`R`\>(`f`): [`Result`](../wiki/Class.Result)\<`T` \| `InferOkTypes`\<`R`\>, `InferErrTypes`\<`R`\>\>

Defined in: [result.ts:307](https://github.com/inaiat/resultar/blob/5caa9df4ac131a038a8cf00ddf06f3184ee68ed1/src/result.ts#L307)

Takes an `Err` value and maps it to a `Result<T, SomeNewType>`.

This is useful for error recovery.

#### Type Parameters

• **R** *extends* [`Result`](../wiki/Class.Result)\<`unknown`, `unknown`\>

#### Parameters

##### f

(`e`) => `R`

A function to apply to an `Err` value, leaving `Ok` values
untouched.

#### Returns

[`Result`](../wiki/Class.Result)\<`T` \| `InferOkTypes`\<`R`\>, `InferErrTypes`\<`R`\>\>

***

### safeUnwrap()

> **safeUnwrap**(): `Generator`\<[`Result`](../wiki/Class.Result)\<`never`, `E`\>, `T`\>

Defined in: [result.ts:503](https://github.com/inaiat/resultar/blob/5caa9df4ac131a038a8cf00ddf06f3184ee68ed1/src/result.ts#L503)

#### Returns

`Generator`\<[`Result`](../wiki/Class.Result)\<`never`, `E`\>, `T`\>

***

### tap()

> **tap**(`fn`): `this`

Defined in: [result.ts:406](https://github.com/inaiat/resultar/blob/5caa9df4ac131a038a8cf00ddf06f3184ee68ed1/src/result.ts#L406)

Performs a side effect for the `Ok` variant of `Result`.

#### Parameters

##### fn

(`t`) => `void`

The function to apply an `OK` value

#### Returns

`this`

the result of applying `f` or an `Err` untouched

***

### tapError()

> **tapError**(`fn`): `this`

Defined in: [result.ts:422](https://github.com/inaiat/resultar/blob/5caa9df4ac131a038a8cf00ddf06f3184ee68ed1/src/result.ts#L422)

Performs a side effect for the `Err` variant of `Result`.

#### Parameters

##### fn

(`e`) => `void`

The function to apply an `Err` value

#### Returns

`this`

the result of applying `f` or an `Ok` untouched

***

### unwrapOr()

> **unwrapOr**\<`A`\>(`defaultValue`): `T` \| `A`

Defined in: [result.ts:357](https://github.com/inaiat/resultar/blob/5caa9df4ac131a038a8cf00ddf06f3184ee68ed1/src/result.ts#L357)

Unwrap the `Ok` value, or return the default if there is an `Err`

#### Type Parameters

• **A**

#### Parameters

##### defaultValue

`A`

#### Returns

`T` \| `A`

#### Implementation of

`Resultable.unwrapOr`

***

### unwrapOrThrow()

> **unwrapOrThrow**(): `T`

Defined in: [result.ts:448](https://github.com/inaiat/resultar/blob/5caa9df4ac131a038a8cf00ddf06f3184ee68ed1/src/result.ts#L448)

#### Returns

`T`

***

### combine()

#### Call Signature

> `static` **combine**\<`T`\>(`resultList`): `CombineResults`\<`T`\>

Defined in: [result.ts:158](https://github.com/inaiat/resultar/blob/5caa9df4ac131a038a8cf00ddf06f3184ee68ed1/src/result.ts#L158)

##### Type Parameters

• **T** *extends* readonly \[[`Result`](../wiki/Class.Result)\<`unknown`, `unknown`\>, [`Result`](../wiki/Class.Result)\<`unknown`, `unknown`\>\]

##### Parameters

###### resultList

`T`

##### Returns

`CombineResults`\<`T`\>

#### Call Signature

> `static` **combine**\<`T`\>(`resultList`): `CombineResults`\<`T`\>

Defined in: [result.ts:164](https://github.com/inaiat/resultar/blob/5caa9df4ac131a038a8cf00ddf06f3184ee68ed1/src/result.ts#L164)

##### Type Parameters

• **T** *extends* readonly [`Result`](../wiki/Class.Result)\<`unknown`, `unknown`\>[]

##### Parameters

###### resultList

`T`

##### Returns

`CombineResults`\<`T`\>

***

### combineWithAllErrors()

#### Call Signature

> `static` **combineWithAllErrors**\<`T`\>(`resultList`): `CombineResultsWithAllErrorsArray`\<`T`\>

Defined in: [result.ts:176](https://github.com/inaiat/resultar/blob/5caa9df4ac131a038a8cf00ddf06f3184ee68ed1/src/result.ts#L176)

##### Type Parameters

• **T** *extends* readonly \[[`Result`](../wiki/Class.Result)\<`unknown`, `unknown`\>, [`Result`](../wiki/Class.Result)\<`unknown`, `unknown`\>\]

##### Parameters

###### resultList

`T`

##### Returns

`CombineResultsWithAllErrorsArray`\<`T`\>

#### Call Signature

> `static` **combineWithAllErrors**\<`T`\>(`resultList`): `CombineResultsWithAllErrorsArray`\<`T`\>

Defined in: [result.ts:182](https://github.com/inaiat/resultar/blob/5caa9df4ac131a038a8cf00ddf06f3184ee68ed1/src/result.ts#L182)

##### Type Parameters

• **T** *extends* readonly [`Result`](../wiki/Class.Result)\<`unknown`, `unknown`\>[]

##### Parameters

###### resultList

`T`

##### Returns

`CombineResultsWithAllErrorsArray`\<`T`\>

***

### err()

#### Call Signature

> `static` **err**\<`T`, `E`\>(`err`): [`Result`](../wiki/Class.Result)\<`T`, `E`\>

Defined in: [result.ts:150](https://github.com/inaiat/resultar/blob/5caa9df4ac131a038a8cf00ddf06f3184ee68ed1/src/result.ts#L150)

##### Type Parameters

• **T** = `never`

• **E** *extends* `string` = `string`

##### Parameters

###### err

`E`

##### Returns

[`Result`](../wiki/Class.Result)\<`T`, `E`\>

#### Call Signature

> `static` **err**\<`T`, `E`\>(`err`): [`Result`](../wiki/Class.Result)\<`T`, `E`\>

Defined in: [result.ts:151](https://github.com/inaiat/resultar/blob/5caa9df4ac131a038a8cf00ddf06f3184ee68ed1/src/result.ts#L151)

##### Type Parameters

• **T** = `never`

• **E** = `unknown`

##### Parameters

###### err

`E`

##### Returns

[`Result`](../wiki/Class.Result)\<`T`, `E`\>

#### Call Signature

> `static` **err**\<`T`, `E`\>(`err`): [`Result`](../wiki/Class.Result)\<`T`, `void`\>

Defined in: [result.ts:153](https://github.com/inaiat/resultar/blob/5caa9df4ac131a038a8cf00ddf06f3184ee68ed1/src/result.ts#L153)

##### Type Parameters

• **T** = `never`

• **E** *extends* `void` = `void`

##### Parameters

###### err

`void`

##### Returns

[`Result`](../wiki/Class.Result)\<`T`, `void`\>

***

### fromThrowable()

> `static` **fromThrowable**\<`Fn`, `E`\>(`fn`, `errorFn`?): (...`args`) => [`Result`](../wiki/Class.Result)\<`ReturnType`\<`Fn`\>, `E`\>

Defined in: [result.ts:108](https://github.com/inaiat/resultar/blob/5caa9df4ac131a038a8cf00ddf06f3184ee68ed1/src/result.ts#L108)

Wraps a function with a try catch, creating a new function with the same
arguments but returning `Ok` if successful, `Err` if the function throws

#### Type Parameters

• **Fn** *extends* (...`args`) => `unknown`

• **E**

#### Parameters

##### fn

`Fn`

function to wrap with ok on success or err on failure

##### errorFn?

(`e`) => `E`

when an error is thrown, this will wrap the error result if provided

#### Returns

`Function`

##### Parameters

###### args

...`Parameters`\<`Fn`\>

##### Returns

[`Result`](../wiki/Class.Result)\<`ReturnType`\<`Fn`\>, `E`\>

***

### ok()

#### Call Signature

> `static` **ok**\<`T`, `E`\>(`value`): [`Result`](../wiki/Class.Result)\<`T`, `E`\>

Defined in: [result.ts:134](https://github.com/inaiat/resultar/blob/5caa9df4ac131a038a8cf00ddf06f3184ee68ed1/src/result.ts#L134)

Creates a new `Result` instance representing a successful operation.

##### Type Parameters

• **T**

• **E** = `never`

##### Parameters

###### value

`T`

The value to be wrapped in the `Result` instance.

##### Returns

[`Result`](../wiki/Class.Result)\<`T`, `E`\>

A new `Result` instance with the provided value.

#### Call Signature

> `static` **ok**\<`T`, `E`\>(`value`): [`Result`](../wiki/Class.Result)\<`void`, `E`\>

Defined in: [result.ts:136](https://github.com/inaiat/resultar/blob/5caa9df4ac131a038a8cf00ddf06f3184ee68ed1/src/result.ts#L136)

Creates a new `Result` instance representing a successful operation.

##### Type Parameters

• **T** *extends* `void` = `void`

• **E** = `never`

##### Parameters

###### value

`void`

The value to be wrapped in the `Result` instance.

##### Returns

[`Result`](../wiki/Class.Result)\<`void`, `E`\>

A new `Result` instance with the provided value.

***

### tryCatch()

> `static` **tryCatch**\<`T`, `E`\>(`fn`, `errorFn`?): [`Result`](../wiki/Class.Result)\<`T`, `E`\>

Defined in: [result.ts:86](https://github.com/inaiat/resultar/blob/5caa9df4ac131a038a8cf00ddf06f3184ee68ed1/src/result.ts#L86)

Creates a `Result` by running a function that might throw.
If the function throws, the error will be caught and returned as an `Err`.
If the function succeeds, the value will be wrapped in an `Ok`.

#### Type Parameters

• **T**

• **E**

#### Parameters

##### fn

() => `Exclude`\<`T`, `Promise`\<`unknown`\>\>

The function to execute, which might throw an error

##### errorFn?

(`e`) => `E`

Optional function to transform the thrown error before wrapping in `Err`

#### Returns

[`Result`](../wiki/Class.Result)\<`T`, `E`\>

A `Result` containing either the function's return value or the caught error

***

### unit()

> `static` **unit**\<`E`\>(): [`Result`](../wiki/Class.Result)\<`undefined`, `E`\>

Defined in: [result.ts:146](https://github.com/inaiat/resultar/blob/5caa9df4ac131a038a8cf00ddf06f3184ee68ed1/src/result.ts#L146)

Creates a new `Result` instance representing a successful operation with an undefined value.

#### Type Parameters

• **E** = `never`

#### Returns

[`Result`](../wiki/Class.Result)\<`undefined`, `E`\>

A new `Result` instance with an undefined value.

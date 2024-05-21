[resultar](../wiki/Home) / Result

# Class: Result\<T, E\>

A `Result` is a type that represents either success (`Ok`) or failure (`Err`).
It is often used to replace exceptions or `null` returns.
`Result` is often used to handle errors in a functional way.
The `Result` type is often used to handle errors in a functional way.

## Type parameters

• **T**

• **E**

## Implements

- `Resultable`\<`T`, `E`\>

## Constructors

### new Result()

> `private` **new Result**\<`T`, `E`\>(`state`): [`Result`](../wiki/Class.Result)\<`T`, `E`\>

#### Parameters

• **state**: `Ok`\<`T`\> \| `Err`\<`E`\>

#### Returns

[`Result`](../wiki/Class.Result)\<`T`, `E`\>

#### Source

[result.ts:139](https://github.com/inaiat/resultar/blob/05e544d9f7557435922ee406d0e6b43b252b7c31/src/result.ts#L139)

## Properties

### error

> `readonly` **error**: `E`

#### Implementation of

`Resultable.error`

#### Source

[result.ts:137](https://github.com/inaiat/resultar/blob/05e544d9f7557435922ee406d0e6b43b252b7c31/src/result.ts#L137)

***

### state

> `private` `readonly` **state**: `Ok`\<`T`\> \| `Err`\<`E`\>

#### Source

[result.ts:139](https://github.com/inaiat/resultar/blob/05e544d9f7557435922ee406d0e6b43b252b7c31/src/result.ts#L139)

***

### value

> `readonly` **value**: `T`

#### Implementation of

`Resultable.value`

#### Source

[result.ts:136](https://github.com/inaiat/resultar/blob/05e544d9f7557435922ee406d0e6b43b252b7c31/src/result.ts#L136)

## Methods

### \_unsafeUnwrap()

> **\_unsafeUnwrap**(`config`?): `T`

**This method is unsafe, and should only be used in a test environments**

Takes a `Result<T, E>` and returns a `T` when the result is an `Ok`, otherwise it throws a custom object.

#### Parameters

• **config?**: `ErrorConfig`

#### Returns

`T`

#### Implementation of

`Resultable._unsafeUnwrap`

#### Source

[result.ts:389](https://github.com/inaiat/resultar/blob/05e544d9f7557435922ee406d0e6b43b252b7c31/src/result.ts#L389)

***

### \_unsafeUnwrapErr()

> **\_unsafeUnwrapErr**(`config`?): `E`

**This method is unsafe, and should only be used in a test environments**

takes a `Result<T, E>` and returns a `E` when the result is an `Err`,
otherwise it throws a custom object.

#### Parameters

• **config?**: `ErrorConfig`

#### Returns

`E`

#### Implementation of

`Resultable._unsafeUnwrapErr`

#### Source

[result.ts:405](https://github.com/inaiat/resultar/blob/05e544d9f7557435922ee406d0e6b43b252b7c31/src/result.ts#L405)

***

### andThen()

> **andThen**\<`X`, `Y`\>(`f`): [`Result`](../wiki/Class.Result)\<`X`, `E` \| `Y`\>

Similar to `map` Except you must return a new `Result`.

This is useful for when you need to do a subsequent computation using the
inner `T` value, but that computation might fail.
Additionally, `andThen` is really useful as a tool to flatten a
`Result<Result<A, E2>, E1>` into a `Result<A, E2>` (see example below).

#### Type parameters

• **X**

• **Y**

#### Parameters

• **f**

The function to apply to the current value

#### Returns

[`Result`](../wiki/Class.Result)\<`X`, `E` \| `Y`\>

#### Source

[result.ts:211](https://github.com/inaiat/resultar/blob/05e544d9f7557435922ee406d0e6b43b252b7c31/src/result.ts#L211)

***

### asyncAndThen()

> **asyncAndThen**\<`X`, `Y`\>(`f`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`X`, `E` \| `Y`\>

Similar to `map` Except you must return a new `Result`.

This is useful for when you need to do a subsequent async computation using
the inner `T` value, but that computation might fail. Must return a ResultAsync

#### Type parameters

• **X**

• **Y**

#### Parameters

• **f**

The function that returns a `ResultAsync` to apply to the current
value

#### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`X`, `E` \| `Y`\>

#### Source

[result.ts:263](https://github.com/inaiat/resultar/blob/05e544d9f7557435922ee406d0e6b43b252b7c31/src/result.ts#L263)

***

### asyncMap()

> **asyncMap**\<`X`\>(`f`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`X`, `E`\>

Maps a `Result<T, E>` to `ResultAsync<U, E>`
by applying an async function to a contained `Ok` value, leaving an `Err`
value untouched.

#### Type parameters

• **X**

#### Parameters

• **f**

An async function to apply an `OK` value

#### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`X`, `E`\>

#### Source

[result.ts:279](https://github.com/inaiat/resultar/blob/05e544d9f7557435922ee406d0e6b43b252b7c31/src/result.ts#L279)

***

### finally()

> **finally**\<`X`, `Y`\>(`f`): `DisposableResult`\<`X`, `Y`\>

This method is used to clean up and release any resources that the `Result`

#### Type parameters

• **X** = `T`

• **Y** = `E`

#### Parameters

• **f**

The function that will be called to clean up the resources

#### Returns

`DisposableResult`\<`X`, `Y`\>

#### Source

[result.ts:372](https://github.com/inaiat/resultar/blob/05e544d9f7557435922ee406d0e6b43b252b7c31/src/result.ts#L372)

***

### if()

> **if**(`fCondition`): `object`

#### Parameters

• **fCondition**

#### Returns

`object`

##### true()

> **true**: \<`X1`, `Y1`\>(`fTrue`) => `object`

###### Type parameters

• **X1**

• **Y1**

###### Parameters

• **fTrue**

###### Returns

`object`

###### false()

> **false**: \<`X2`, `Y2`\>(`fFalse`) => [`Result`](../wiki/Class.Result)\<`X1` \| `X2`, `E` \| `Y1` \| `Y2`\>

###### Type parameters

• **X2**

• **Y2**

###### Parameters

• **fFalse**

###### Returns

[`Result`](../wiki/Class.Result)\<`X1` \| `X2`, `E` \| `Y1` \| `Y2`\>

#### Source

[result.ts:219](https://github.com/inaiat/resultar/blob/05e544d9f7557435922ee406d0e6b43b252b7c31/src/result.ts#L219)

***

### isErr()

> **isErr**(): `boolean`

Used to check if a `Result` is an `Err`

#### Returns

`boolean`

`true` if the result is an `Err` variant of Result

#### Implementation of

`Resultable.isErr`

#### Source

[result.ts:163](https://github.com/inaiat/resultar/blob/05e544d9f7557435922ee406d0e6b43b252b7c31/src/result.ts#L163)

***

### isOk()

> **isOk**(): `boolean`

Used to check if a `Result` is an `OK`

#### Returns

`boolean`

`true` if the result is an `OK` variant of Result

#### Implementation of

`Resultable.isOk`

#### Source

[result.ts:154](https://github.com/inaiat/resultar/blob/05e544d9f7557435922ee406d0e6b43b252b7c31/src/result.ts#L154)

***

### log()

> **log**(`fn`): `this`

Performs a side effect no matter what the `Result` variant is.

#### Parameters

• **fn**

The function to apply an `OK` value

#### Returns

`this`

the result of applying `f` or an `Err` untouched

#### Source

[result.ts:328](https://github.com/inaiat/resultar/blob/05e544d9f7557435922ee406d0e6b43b252b7c31/src/result.ts#L328)

***

### map()

> **map**\<`X`\>(`f`): [`Result`](../wiki/Class.Result)\<`X`, `E`\>

Maps a `Result<T, E>` to `Result<U, E>`
by applying a function to a contained `Ok` value, leaving an `Err` value
untouched.

#### Type parameters

• **X**

#### Parameters

• **f**

The function to apply an `OK` value

#### Returns

[`Result`](../wiki/Class.Result)\<`X`, `E`\>

the result of applying `f` or an `Err` untouched

#### Source

[result.ts:175](https://github.com/inaiat/resultar/blob/05e544d9f7557435922ee406d0e6b43b252b7c31/src/result.ts#L175)

***

### mapErr()

> **mapErr**\<`X`\>(`fn`): [`Result`](../wiki/Class.Result)\<`T`, `X`\>

Maps a `Result<T, E>` to `Result<T, F>` by applying a function to a
contained `Err` value, leaving an `Ok` value untouched.

This function can be used to pass through a successful result while
handling an error.

#### Type parameters

• **X**

#### Parameters

• **fn**

#### Returns

[`Result`](../wiki/Class.Result)\<`T`, `X`\>

#### Source

[result.ts:193](https://github.com/inaiat/resultar/blob/05e544d9f7557435922ee406d0e6b43b252b7c31/src/result.ts#L193)

***

### match()

> **match**\<`X`\>(`fnOk`, `fnErr`): `X`

Given 2 functions (one for the `Ok` variant and one for the `Err` variant)
execute the function that matches the `Result` variant.

Match callbacks do not necessitate to return a `Result`, however you can
return a `Result` if you want to.

`match` is like chaining `map` and `mapErr`, with the distinction that
with `match` both functions must have the same return type.

#### Type parameters

• **X**

#### Parameters

• **fnOk**

• **fnErr**

#### Returns

`X`

#### Source

[result.ts:314](https://github.com/inaiat/resultar/blob/05e544d9f7557435922ee406d0e6b43b252b7c31/src/result.ts#L314)

***

### orElse()

> **orElse**\<`R`\>(`f`): [`Result`](../wiki/Class.Result)\<`T` \| `InferOkTypes`\<`R`\>, `InferErrTypes`\<`R`\>\>

Takes an `Err` value and maps it to a `Result<T, SomeNewType>`.

This is useful for error recovery.

#### Type parameters

• **R** *extends* [`Result`](../wiki/Class.Result)\<`unknown`, `unknown`\>

#### Parameters

• **f**

A function to apply to an `Err` value, leaving `Ok` values
untouched.

#### Returns

[`Result`](../wiki/Class.Result)\<`T` \| `InferOkTypes`\<`R`\>, `InferErrTypes`\<`R`\>\>

#### Source

[result.ts:243](https://github.com/inaiat/resultar/blob/05e544d9f7557435922ee406d0e6b43b252b7c31/src/result.ts#L243)

***

### safeUnwrap()

> **safeUnwrap**(): `Generator`\<[`Result`](../wiki/Class.Result)\<`never`, `E`\>, `T`, `unknown`\>

#### Returns

`Generator`\<[`Result`](../wiki/Class.Result)\<`never`, `E`\>, `T`, `unknown`\>

#### Source

[result.ts:413](https://github.com/inaiat/resultar/blob/05e544d9f7557435922ee406d0e6b43b252b7c31/src/result.ts#L413)

***

### tap()

> **tap**(`fn`): `this`

Performs a side effect for the `Ok` variant of `Result`.

#### Parameters

• **fn**

The function to apply an `OK` value

#### Returns

`this`

the result of applying `f` or an `Err` untouched

#### Source

[result.ts:342](https://github.com/inaiat/resultar/blob/05e544d9f7557435922ee406d0e6b43b252b7c31/src/result.ts#L342)

***

### tapError()

> **tapError**(`fn`): `this`

Performs a side effect for the `Err` variant of `Result`.

#### Parameters

• **fn**

The function to apply an `Err` value

#### Returns

`this`

the result of applying `f` or an `Ok` untouched

#### Source

[result.ts:358](https://github.com/inaiat/resultar/blob/05e544d9f7557435922ee406d0e6b43b252b7c31/src/result.ts#L358)

***

### unwrapOr()

> **unwrapOr**\<`A`\>(`defaultValue`): `T` \| `A`

Unwrap the `Ok` value, or return the default if there is an `Err`

#### Type parameters

• **A**

#### Parameters

• **defaultValue**: `A`

#### Returns

`T` \| `A`

#### Implementation of

`Resultable.unwrapOr`

#### Source

[result.ts:292](https://github.com/inaiat/resultar/blob/05e544d9f7557435922ee406d0e6b43b252b7c31/src/result.ts#L292)

***

### combine()

#### combine(resultList)

> `static` **combine**\<`T`\>(`resultList`): `CombineResults`\<`T`\>

##### Type parameters

• **T** *extends* readonly [[`Result`](../wiki/Class.Result)\<`unknown`, `unknown`\>, [`Result`](../wiki/Class.Result)\<`unknown`, `unknown`\>]

##### Parameters

• **resultList**: `T`

##### Returns

`CombineResults`\<`T`\>

##### Source

[result.ts:112](https://github.com/inaiat/resultar/blob/05e544d9f7557435922ee406d0e6b43b252b7c31/src/result.ts#L112)

#### combine(resultList)

> `static` **combine**\<`T`\>(`resultList`): `CombineResults`\<`T`\>

##### Type parameters

• **T** *extends* readonly [`Result`](../wiki/Class.Result)\<`unknown`, `unknown`\>[]

##### Parameters

• **resultList**: `T`

##### Returns

`CombineResults`\<`T`\>

##### Source

[result.ts:115](https://github.com/inaiat/resultar/blob/05e544d9f7557435922ee406d0e6b43b252b7c31/src/result.ts#L115)

***

### combineWithAllErrors()

#### combineWithAllErrors(resultList)

> `static` **combineWithAllErrors**\<`T`\>(`resultList`): `CombineResultsWithAllErrorsArray`\<`T`\>

##### Type parameters

• **T** *extends* readonly [[`Result`](../wiki/Class.Result)\<`unknown`, `unknown`\>, [`Result`](../wiki/Class.Result)\<`unknown`, `unknown`\>]

##### Parameters

• **resultList**: `T`

##### Returns

`CombineResultsWithAllErrorsArray`\<`T`\>

##### Source

[result.ts:124](https://github.com/inaiat/resultar/blob/05e544d9f7557435922ee406d0e6b43b252b7c31/src/result.ts#L124)

#### combineWithAllErrors(resultList)

> `static` **combineWithAllErrors**\<`T`\>(`resultList`): `CombineResultsWithAllErrorsArray`\<`T`\>

##### Type parameters

• **T** *extends* readonly [`Result`](../wiki/Class.Result)\<`unknown`, `unknown`\>[]

##### Parameters

• **resultList**: `T`

##### Returns

`CombineResultsWithAllErrorsArray`\<`T`\>

##### Source

[result.ts:127](https://github.com/inaiat/resultar/blob/05e544d9f7557435922ee406d0e6b43b252b7c31/src/result.ts#L127)

***

### err()

> `static` **err**\<`T`, `E`\>(`error`): [`Result`](../wiki/Class.Result)\<`T`, `E`\>

#### Type parameters

• **T** = `never`

• **E** = `unknown`

#### Parameters

• **error**: `E`

#### Returns

[`Result`](../wiki/Class.Result)\<`T`, `E`\>

#### Source

[result.ts:108](https://github.com/inaiat/resultar/blob/05e544d9f7557435922ee406d0e6b43b252b7c31/src/result.ts#L108)

***

### fromThrowable()

> `static` **fromThrowable**\<`Fn`, `E`\>(`fn`, `errorFn`?): (...`args`) => [`Result`](../wiki/Class.Result)\<`ReturnType`\<`Fn`\>, `E`\>

Wraps a function with a try catch, creating a new function with the same
arguments but returning `Ok` if successful, `Err` if the function throws

#### Type parameters

• **Fn** *extends* (...`args`) => `unknown`

• **E**

#### Parameters

• **fn**: `Fn`

function to wrap with ok on success or err on failure

• **errorFn?**

when an error is thrown, this will wrap the error result if provided

#### Returns

`Function`

##### Parameters

• ...**args**: `Parameters`\<`Fn`\>

##### Returns

[`Result`](../wiki/Class.Result)\<`ReturnType`\<`Fn`\>, `E`\>

#### Source

[result.ts:86](https://github.com/inaiat/resultar/blob/05e544d9f7557435922ee406d0e6b43b252b7c31/src/result.ts#L86)

***

### ok()

> `static` **ok**\<`T`, `E`\>(`value`): [`Result`](../wiki/Class.Result)\<`T`, `E`\>

#### Type parameters

• **T**

• **E** = `never`

#### Parameters

• **value**: `T`

#### Returns

[`Result`](../wiki/Class.Result)\<`T`, `E`\>

#### Source

[result.ts:104](https://github.com/inaiat/resultar/blob/05e544d9f7557435922ee406d0e6b43b252b7c31/src/result.ts#L104)

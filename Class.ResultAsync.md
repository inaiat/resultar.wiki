[resultar](../wiki/Home) / ResultAsync

# Class: ResultAsync\<T, E\>

The ResultAsync type.
This is a union of `Result` and `PromiseLike<Result>`

## Type Parameters

• **T**

• **E**

## Implements

- `PromiseLike`\<[`Result`](../wiki/Class.Result)\<`T`, `E`\>\>

## Constructors

### new ResultAsync()

> **new ResultAsync**\<`T`, `E`\>(`res`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

#### Parameters

• **res**: `Promise`\<[`Result`](../wiki/Class.Result)\<`T`, `E`\>\>

#### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

#### Defined in

[result-async.ts:229](https://github.com/inaiat/resultar/blob/dacb8489735ff9fa0e69daaf8945115a430e2004/src/result-async.ts#L229)

## Methods

### andThen()

#### andThen(f)

> **andThen**\<`R`\>(`f`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`InferOkTypes`\<`R`\>, `E` \| `InferErrTypes`\<`R`\>\>

##### Type Parameters

• **R** *extends* [`Result`](../wiki/Class.Result)\<`unknown`, `unknown`\>

##### Parameters

• **f**

##### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`InferOkTypes`\<`R`\>, `E` \| `InferErrTypes`\<`R`\>\>

##### Defined in

[result-async.ts:264](https://github.com/inaiat/resultar/blob/dacb8489735ff9fa0e69daaf8945115a430e2004/src/result-async.ts#L264)

#### andThen(f)

> **andThen**\<`R`\>(`f`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`InferAsyncOkTypes`\<`R`\>, `E` \| `InferAsyncErrTypes`\<`R`\>\>

##### Type Parameters

• **R** *extends* [`ResultAsync`](../wiki/Class.ResultAsync)\<`unknown`, `unknown`\>

##### Parameters

• **f**

##### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`InferAsyncOkTypes`\<`R`\>, `E` \| `InferAsyncErrTypes`\<`R`\>\>

##### Defined in

[result-async.ts:267](https://github.com/inaiat/resultar/blob/dacb8489735ff9fa0e69daaf8945115a430e2004/src/result-async.ts#L267)

#### andThen(f)

> **andThen**\<`U`, `F`\>(`f`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`U`, `E` \| `F`\>

##### Type Parameters

• **U**

• **F**

##### Parameters

• **f**

##### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`U`, `E` \| `F`\>

##### Defined in

[result-async.ts:270](https://github.com/inaiat/resultar/blob/dacb8489735ff9fa0e69daaf8945115a430e2004/src/result-async.ts#L270)

***

### finally()

> **finally**(`f`): `DisposableResultAsync`\<`T`, `E`\>

#### Parameters

• **f**

#### Returns

`DisposableResultAsync`\<`T`, `E`\>

#### Defined in

[result-async.ts:403](https://github.com/inaiat/resultar/blob/dacb8489735ff9fa0e69daaf8945115a430e2004/src/result-async.ts#L403)

***

### if()

> **if**(`fCondition`): `object`

#### Parameters

• **fCondition**

#### Returns

`object`

##### true()

> **true**: \<`X1`, `Y1`\>(`fTrue`) => `object`

###### Type Parameters

• **X1**

• **Y1**

###### Parameters

• **fTrue**

###### Returns

`object`

###### false()

> **false**: \<`X2`, `Y2`\>(`fFalse`) => [`ResultAsync`](../wiki/Class.ResultAsync)\<`X1` \| `X2`, `E` \| `Y1` \| `Y2`\>

###### Type Parameters

• **X2**

• **Y2**

###### Parameters

• **fFalse**

###### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`X1` \| `X2`, `E` \| `Y1` \| `Y2`\>

#### Defined in

[result-async.ts:287](https://github.com/inaiat/resultar/blob/dacb8489735ff9fa0e69daaf8945115a430e2004/src/result-async.ts#L287)

***

### log()

> **log**(`f`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

Performs a side effect for the `Ok` variant of `ResultAsync`.
This function can be used for control flow based on result values.

#### Parameters

• **f**

The function to call if the result is `Ok`

#### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

`self` if the result is `Err`, otherwise the result of `f`

#### Defined in

[result-async.ts:338](https://github.com/inaiat/resultar/blob/dacb8489735ff9fa0e69daaf8945115a430e2004/src/result-async.ts#L338)

***

### map()

> **map**\<`X`\>(`f`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`X`, `E`\>

#### Type Parameters

• **X**

#### Parameters

• **f**

#### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`X`, `E`\>

#### Defined in

[result-async.ts:250](https://github.com/inaiat/resultar/blob/dacb8489735ff9fa0e69daaf8945115a430e2004/src/result-async.ts#L250)

***

### mapErr()

> **mapErr**\<`U`\>(`f`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `U`\>

#### Type Parameters

• **U**

#### Parameters

• **f**

#### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `U`\>

#### Defined in

[result-async.ts:240](https://github.com/inaiat/resultar/blob/dacb8489735ff9fa0e69daaf8945115a430e2004/src/result-async.ts#L240)

***

### match()

> **match**\<`X`\>(`ok`, `err`): `Promise`\<`X`\>

#### Type Parameters

• **X**

#### Parameters

• **ok**

• **err**

#### Returns

`Promise`\<`X`\>

#### Defined in

[result-async.ts:324](https://github.com/inaiat/resultar/blob/dacb8489735ff9fa0e69daaf8945115a430e2004/src/result-async.ts#L324)

***

### orElse()

#### orElse(f)

> **orElse**\<`R`\>(`f`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T` \| `InferOkTypes`\<`R`\>, `InferErrTypes`\<`R`\>\>

##### Type Parameters

• **R** *extends* [`Result`](../wiki/Class.Result)\<`unknown`, `unknown`\>

##### Parameters

• **f**

##### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T` \| `InferOkTypes`\<`R`\>, `InferErrTypes`\<`R`\>\>

##### Defined in

[result-async.ts:303](https://github.com/inaiat/resultar/blob/dacb8489735ff9fa0e69daaf8945115a430e2004/src/result-async.ts#L303)

#### orElse(f)

> **orElse**\<`R`\>(`f`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T` \| `InferAsyncOkTypes`\<`R`\>, `InferAsyncErrTypes`\<`R`\>\>

##### Type Parameters

• **R** *extends* [`ResultAsync`](../wiki/Class.ResultAsync)\<`unknown`, `unknown`\>

##### Parameters

• **f**

##### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T` \| `InferAsyncOkTypes`\<`R`\>, `InferAsyncErrTypes`\<`R`\>\>

##### Defined in

[result-async.ts:306](https://github.com/inaiat/resultar/blob/dacb8489735ff9fa0e69daaf8945115a430e2004/src/result-async.ts#L306)

#### orElse(f)

> **orElse**\<`U`, `A`\>(`f`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T` \| `U`, `A`\>

##### Type Parameters

• **U**

• **A**

##### Parameters

• **f**

##### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T` \| `U`, `A`\>

##### Defined in

[result-async.ts:309](https://github.com/inaiat/resultar/blob/dacb8489735ff9fa0e69daaf8945115a430e2004/src/result-async.ts#L309)

***

### safeUnwrap()

> **safeUnwrap**(): `AsyncGenerator`\<[`Result`](../wiki/Class.Result)\<`never`, `E`\>, `T`, `unknown`\>

Emulates Rust's `?` operator in `safeTry`'s body. See also `safeTry`.

#### Returns

`AsyncGenerator`\<[`Result`](../wiki/Class.Result)\<`never`, `E`\>, `T`, `unknown`\>

#### Defined in

[result-async.ts:421](https://github.com/inaiat/resultar/blob/dacb8489735ff9fa0e69daaf8945115a430e2004/src/result-async.ts#L421)

***

### tap()

> **tap**(`f`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

Performs a side effect for the `Ok` variant of `ResultAsync`.
This function can be used for control flow based on result values.

#### Parameters

• **f**

The function to call if the result is `Ok`

#### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

`self` if the result is `Err`, otherwise the result of `f`

#### Defined in

[result-async.ts:364](https://github.com/inaiat/resultar/blob/dacb8489735ff9fa0e69daaf8945115a430e2004/src/result-async.ts#L364)

***

### tapError()

> **tapError**(`f`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

Performs a side effect for the `Err` variant of `ResultAsync`.
This function can be used for control flow based on result values.

#### Parameters

• **f**

The function to call if the result is `Err`

#### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

`self` if the result is `Ok`, otherwise the result of `f`

#### Example

```ts

```

#### Defined in

[result-async.ts:387](https://github.com/inaiat/resultar/blob/dacb8489735ff9fa0e69daaf8945115a430e2004/src/result-async.ts#L387)

***

### then()

> **then**\<`A`, `B`\>(`successCallback`?, `failureCallback`?): `PromiseLike`\<`A` \| `B`\>

Attaches callbacks for the resolution and/or rejection of the Promise.

#### Type Parameters

• **A**

• **B**

#### Parameters

• **successCallback?**

• **failureCallback?**

#### Returns

`PromiseLike`\<`A` \| `B`\>

A Promise for the completion of which ever callback is executed.

#### Implementation of

`PromiseLike.then`

#### Defined in

[result-async.ts:233](https://github.com/inaiat/resultar/blob/dacb8489735ff9fa0e69daaf8945115a430e2004/src/result-async.ts#L233)

***

### unwrapOr()

> **unwrapOr**\<`A`\>(`t`): `Promise`\<`T` \| `A`\>

#### Type Parameters

• **A**

#### Parameters

• **t**: `A`

#### Returns

`Promise`\<`T` \| `A`\>

#### Defined in

[result-async.ts:328](https://github.com/inaiat/resultar/blob/dacb8489735ff9fa0e69daaf8945115a430e2004/src/result-async.ts#L328)

***

### combine()

#### combine(asyncResultList)

> `static` **combine**\<`T`\>(`asyncResultList`): `CombineResultAsyncs`\<`T`\>

##### Type Parameters

• **T** *extends* readonly [[`ResultAsync`](../wiki/Class.ResultAsync)\<`unknown`, `unknown`\>, [`ResultAsync`](../wiki/Class.ResultAsync)\<`unknown`, `unknown`\>]

##### Parameters

• **asyncResultList**: `T`

##### Returns

`CombineResultAsyncs`\<`T`\>

##### Defined in

[result-async.ts:174](https://github.com/inaiat/resultar/blob/dacb8489735ff9fa0e69daaf8945115a430e2004/src/result-async.ts#L174)

#### combine(asyncResultList)

> `static` **combine**\<`T`\>(`asyncResultList`): `CombineResultAsyncs`\<`T`\>

##### Type Parameters

• **T** *extends* readonly [`ResultAsync`](../wiki/Class.ResultAsync)\<`unknown`, `unknown`\>[]

##### Parameters

• **asyncResultList**: `T`

##### Returns

`CombineResultAsyncs`\<`T`\>

##### Defined in

[result-async.ts:177](https://github.com/inaiat/resultar/blob/dacb8489735ff9fa0e69daaf8945115a430e2004/src/result-async.ts#L177)

***

### combineWithAllErrors()

#### combineWithAllErrors(asyncResultList)

> `static` **combineWithAllErrors**\<`T`\>(`asyncResultList`): `CombineResultsWithAllErrorsArrayAsync`\<`T`\>

##### Type Parameters

• **T** *extends* readonly [[`ResultAsync`](../wiki/Class.ResultAsync)\<`unknown`, `unknown`\>, [`ResultAsync`](../wiki/Class.ResultAsync)\<`unknown`, `unknown`\>]

##### Parameters

• **asyncResultList**: `T`

##### Returns

`CombineResultsWithAllErrorsArrayAsync`\<`T`\>

##### Defined in

[result-async.ts:186](https://github.com/inaiat/resultar/blob/dacb8489735ff9fa0e69daaf8945115a430e2004/src/result-async.ts#L186)

#### combineWithAllErrors(asyncResultList)

> `static` **combineWithAllErrors**\<`T`\>(`asyncResultList`): `CombineResultsWithAllErrorsArrayAsync`\<`T`\>

##### Type Parameters

• **T** *extends* readonly [`ResultAsync`](../wiki/Class.ResultAsync)\<`unknown`, `unknown`\>[]

##### Parameters

• **asyncResultList**: `T`

##### Returns

`CombineResultsWithAllErrorsArrayAsync`\<`T`\>

##### Defined in

[result-async.ts:189](https://github.com/inaiat/resultar/blob/dacb8489735ff9fa0e69daaf8945115a430e2004/src/result-async.ts#L189)

***

### errAsync()

> `static` **errAsync**\<`T`, `E`\>(`error`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

Returns a ResultAsync instance that is immediately resolved with a Result.err(error).

#### Type Parameters

• **T** = `never`

• **E** = `unknown`

#### Parameters

• **error**: `E`

The error to be wrapped in a Result.err.

#### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

A ResultAsync instance with the given error and value type T.

#### Defined in

[result-async.ts:138](https://github.com/inaiat/resultar/blob/dacb8489735ff9fa0e69daaf8945115a430e2004/src/result-async.ts#L138)

***

### fromPromise()

> `static` **fromPromise**\<`T`, `E`\>(`promise`, `errorFn`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

Returns a ResultAsync instance that is resolved with a Result.ok(value) or Result.err(error)
based on the provided promise.

#### Type Parameters

• **T**

• **E**

#### Parameters

• **promise**: `PromiseLike`\<`T`\>

The promise to be wrapped in a ResultAsync.

• **errorFn**

A function that transforms the error from the promise into the error type E.

#### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

A ResultAsync instance with the given promise and error type E.

#### Defined in

[result-async.ts:165](https://github.com/inaiat/resultar/blob/dacb8489735ff9fa0e69daaf8945115a430e2004/src/result-async.ts#L165)

***

### fromSafePromise()

> `static` **fromSafePromise**\<`T`, `E`\>(`promise`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

Returns a ResultAsync instance that is resolved with a Result.ok(value) or Result.err(error)
based on the provided promise.

#### Type Parameters

• **T**

• **E** = `never`

#### Parameters

• **promise**: `PromiseLike`\<`T`\>

The promise to be wrapped in a ResultAsync.

#### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

A ResultAsync instance with the given promise and error type E.

#### Defined in

[result-async.ts:149](https://github.com/inaiat/resultar/blob/dacb8489735ff9fa0e69daaf8945115a430e2004/src/result-async.ts#L149)

***

### fromThrowable()

> `static` **fromThrowable**\<`A`, `T`, `E`\>(`fn`, `errorFn`?): (...`args`) => [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

Wraps a async function with a try catch, creating a new function with the same
arguments but returning `Ok` if successful, `Err` if the function throws

#### Type Parameters

• **A** *extends* readonly `any`[]

• **T**

• **E**

#### Parameters

• **fn**

function to wrap with ok on success or err on failure

• **errorFn?**

when an error is thrown, this will wrap the error result if provided

#### Returns

`Function`

a new function that returns a `ResultAsync`

##### Parameters

• ...**args**: `A`

##### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

#### Defined in

[result-async.ts:209](https://github.com/inaiat/resultar/blob/dacb8489735ff9fa0e69daaf8945115a430e2004/src/result-async.ts#L209)

***

### okAsync()

> `static` **okAsync**\<`T`, `E`\>(`value`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

Returns a ResultAsync instance that is immediately resolved with a Result.ok(value).

#### Type Parameters

• **T**

• **E** = `never`

#### Parameters

• **value**: `T`

The value to be wrapped in a Result.ok.

#### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

A ResultAsync instance with the given value and error type E.

#### Defined in

[result-async.ts:119](https://github.com/inaiat/resultar/blob/dacb8489735ff9fa0e69daaf8945115a430e2004/src/result-async.ts#L119)

***

### unitAsync()

> `static` **unitAsync**\<`E`\>(): [`ResultAsync`](../wiki/Class.ResultAsync)\<`undefined`, `E`\>

Returns a ResultAsync that is immediately resolved with a Result.ok(undefined) value.

#### Type Parameters

• **E** = `never`

#### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`undefined`, `E`\>

A ResultAsync instance with undefined as the value type and E as the error type.

#### Defined in

[result-async.ts:128](https://github.com/inaiat/resultar/blob/dacb8489735ff9fa0e69daaf8945115a430e2004/src/result-async.ts#L128)

[resultar](../wiki/Home) / ResultAsync

# Class: ResultAsync\<T, E\>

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

[result-async.ts:189](https://github.com/inaiat/resultar/blob/c8c96d42f930b148cb629f15590423b23ac01821/src/result-async.ts#L189)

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

[result-async.ts:224](https://github.com/inaiat/resultar/blob/c8c96d42f930b148cb629f15590423b23ac01821/src/result-async.ts#L224)

#### andThen(f)

> **andThen**\<`R`\>(`f`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`InferAsyncOkTypes`\<`R`\>, `E` \| `InferAsyncErrTypes`\<`R`\>\>

##### Type Parameters

• **R** *extends* [`ResultAsync`](../wiki/Class.ResultAsync)\<`unknown`, `unknown`\>

##### Parameters

• **f**

##### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`InferAsyncOkTypes`\<`R`\>, `E` \| `InferAsyncErrTypes`\<`R`\>\>

##### Defined in

[result-async.ts:227](https://github.com/inaiat/resultar/blob/c8c96d42f930b148cb629f15590423b23ac01821/src/result-async.ts#L227)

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

[result-async.ts:230](https://github.com/inaiat/resultar/blob/c8c96d42f930b148cb629f15590423b23ac01821/src/result-async.ts#L230)

***

### finally()

> **finally**(`f`): `DisposableResultAsync`\<`T`, `E`\>

#### Parameters

• **f**

#### Returns

`DisposableResultAsync`\<`T`, `E`\>

#### Defined in

[result-async.ts:363](https://github.com/inaiat/resultar/blob/c8c96d42f930b148cb629f15590423b23ac01821/src/result-async.ts#L363)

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

[result-async.ts:247](https://github.com/inaiat/resultar/blob/c8c96d42f930b148cb629f15590423b23ac01821/src/result-async.ts#L247)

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

[result-async.ts:298](https://github.com/inaiat/resultar/blob/c8c96d42f930b148cb629f15590423b23ac01821/src/result-async.ts#L298)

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

[result-async.ts:210](https://github.com/inaiat/resultar/blob/c8c96d42f930b148cb629f15590423b23ac01821/src/result-async.ts#L210)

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

[result-async.ts:200](https://github.com/inaiat/resultar/blob/c8c96d42f930b148cb629f15590423b23ac01821/src/result-async.ts#L200)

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

[result-async.ts:284](https://github.com/inaiat/resultar/blob/c8c96d42f930b148cb629f15590423b23ac01821/src/result-async.ts#L284)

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

[result-async.ts:263](https://github.com/inaiat/resultar/blob/c8c96d42f930b148cb629f15590423b23ac01821/src/result-async.ts#L263)

#### orElse(f)

> **orElse**\<`R`\>(`f`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T` \| `InferAsyncOkTypes`\<`R`\>, `InferAsyncErrTypes`\<`R`\>\>

##### Type Parameters

• **R** *extends* [`ResultAsync`](../wiki/Class.ResultAsync)\<`unknown`, `unknown`\>

##### Parameters

• **f**

##### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T` \| `InferAsyncOkTypes`\<`R`\>, `InferAsyncErrTypes`\<`R`\>\>

##### Defined in

[result-async.ts:266](https://github.com/inaiat/resultar/blob/c8c96d42f930b148cb629f15590423b23ac01821/src/result-async.ts#L266)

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

[result-async.ts:269](https://github.com/inaiat/resultar/blob/c8c96d42f930b148cb629f15590423b23ac01821/src/result-async.ts#L269)

***

### safeUnwrap()

> **safeUnwrap**(): `AsyncGenerator`\<[`Result`](../wiki/Class.Result)\<`never`, `E`\>, `T`, `unknown`\>

Emulates Rust's `?` operator in `safeTry`'s body. See also `safeTry`.

#### Returns

`AsyncGenerator`\<[`Result`](../wiki/Class.Result)\<`never`, `E`\>, `T`, `unknown`\>

#### Defined in

[result-async.ts:381](https://github.com/inaiat/resultar/blob/c8c96d42f930b148cb629f15590423b23ac01821/src/result-async.ts#L381)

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

[result-async.ts:324](https://github.com/inaiat/resultar/blob/c8c96d42f930b148cb629f15590423b23ac01821/src/result-async.ts#L324)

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

[result-async.ts:347](https://github.com/inaiat/resultar/blob/c8c96d42f930b148cb629f15590423b23ac01821/src/result-async.ts#L347)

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

[result-async.ts:193](https://github.com/inaiat/resultar/blob/c8c96d42f930b148cb629f15590423b23ac01821/src/result-async.ts#L193)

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

[result-async.ts:288](https://github.com/inaiat/resultar/blob/c8c96d42f930b148cb629f15590423b23ac01821/src/result-async.ts#L288)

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

[result-async.ts:134](https://github.com/inaiat/resultar/blob/c8c96d42f930b148cb629f15590423b23ac01821/src/result-async.ts#L134)

#### combine(asyncResultList)

> `static` **combine**\<`T`\>(`asyncResultList`): `CombineResultAsyncs`\<`T`\>

##### Type Parameters

• **T** *extends* readonly [`ResultAsync`](../wiki/Class.ResultAsync)\<`unknown`, `unknown`\>[]

##### Parameters

• **asyncResultList**: `T`

##### Returns

`CombineResultAsyncs`\<`T`\>

##### Defined in

[result-async.ts:137](https://github.com/inaiat/resultar/blob/c8c96d42f930b148cb629f15590423b23ac01821/src/result-async.ts#L137)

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

[result-async.ts:146](https://github.com/inaiat/resultar/blob/c8c96d42f930b148cb629f15590423b23ac01821/src/result-async.ts#L146)

#### combineWithAllErrors(asyncResultList)

> `static` **combineWithAllErrors**\<`T`\>(`asyncResultList`): `CombineResultsWithAllErrorsArrayAsync`\<`T`\>

##### Type Parameters

• **T** *extends* readonly [`ResultAsync`](../wiki/Class.ResultAsync)\<`unknown`, `unknown`\>[]

##### Parameters

• **asyncResultList**: `T`

##### Returns

`CombineResultsWithAllErrorsArrayAsync`\<`T`\>

##### Defined in

[result-async.ts:149](https://github.com/inaiat/resultar/blob/c8c96d42f930b148cb629f15590423b23ac01821/src/result-async.ts#L149)

***

### errAsync()

> `static` **errAsync**\<`T`, `E`\>(`error`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

#### Type Parameters

• **T** = `never`

• **E** = `unknown`

#### Parameters

• **error**: `E`

#### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

#### Defined in

[result-async.ts:113](https://github.com/inaiat/resultar/blob/c8c96d42f930b148cb629f15590423b23ac01821/src/result-async.ts#L113)

***

### fromPromise()

> `static` **fromPromise**\<`T`, `E`\>(`promise`, `errorFn`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

#### Type Parameters

• **T**

• **E**

#### Parameters

• **promise**: `PromiseLike`\<`T`\>

• **errorFn**

#### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

#### Defined in

[result-async.ts:125](https://github.com/inaiat/resultar/blob/c8c96d42f930b148cb629f15590423b23ac01821/src/result-async.ts#L125)

***

### fromSafePromise()

> `static` **fromSafePromise**\<`T`, `E`\>(`promise`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

#### Type Parameters

• **T**

• **E** = `never`

#### Parameters

• **promise**: `PromiseLike`\<`T`\>

#### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

#### Defined in

[result-async.ts:117](https://github.com/inaiat/resultar/blob/c8c96d42f930b148cb629f15590423b23ac01821/src/result-async.ts#L117)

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

[result-async.ts:169](https://github.com/inaiat/resultar/blob/c8c96d42f930b148cb629f15590423b23ac01821/src/result-async.ts#L169)

***

### okAsync()

> `static` **okAsync**\<`T`, `E`\>(`value`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

#### Type Parameters

• **T**

• **E** = `never`

#### Parameters

• **value**: `T`

#### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

#### Defined in

[result-async.ts:109](https://github.com/inaiat/resultar/blob/c8c96d42f930b148cb629f15590423b23ac01821/src/result-async.ts#L109)

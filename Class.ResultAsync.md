[resultar](../wiki/Home) / ResultAsync

# Class: ResultAsync\<T, E\>

## Type parameters

• **T**

• **E**

## Implements

- `PromiseLike`\<[`Result`](../wiki/Class.Result)\<`T`, `E`\>\>

## Constructors

### new ResultAsync(res)

> **new ResultAsync**\<`T`, `E`\>(`res`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

#### Parameters

• **res**: `Promise`\<[`Result`](../wiki/Class.Result)\<`T`, `E`\>\>

#### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

#### Source

[result-async.ts:199](https://github.com/inaiat/resultar/blob/33e0a1c9ea9e88bca15bf7c58b130a05bdd0f367/src/result-async.ts#L199)

## Properties

### innerPromise

> **`private`** **`readonly`** **innerPromise**: `Promise`\<[`Result`](../wiki/Class.Result)\<`T`, `E`\>\>

#### Source

[result-async.ts:197](https://github.com/inaiat/resultar/blob/33e0a1c9ea9e88bca15bf7c58b130a05bdd0f367/src/result-async.ts#L197)

## Methods

### andThen()

#### andThen(f)

> **andThen**\<`R`\>(`f`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`InferOkTypes`\<`R`\>, `E` \| `InferErrTypes`\<`R`\>\>

##### Type parameters

• **R** extends [`Result`](../wiki/Class.Result)\<`unknown`, `unknown`\>

##### Parameters

• **f**

##### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`InferOkTypes`\<`R`\>, `E` \| `InferErrTypes`\<`R`\>\>

##### Source

[result-async.ts:234](https://github.com/inaiat/resultar/blob/33e0a1c9ea9e88bca15bf7c58b130a05bdd0f367/src/result-async.ts#L234)

#### andThen(f)

> **andThen**\<`R`\>(`f`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`InferAsyncOkTypes`\<`R`\>, `E` \| `InferAsyncErrTypes`\<`R`\>\>

##### Type parameters

• **R** extends [`ResultAsync`](../wiki/Class.ResultAsync)\<`unknown`, `unknown`\>

##### Parameters

• **f**

##### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`InferAsyncOkTypes`\<`R`\>, `E` \| `InferAsyncErrTypes`\<`R`\>\>

##### Source

[result-async.ts:237](https://github.com/inaiat/resultar/blob/33e0a1c9ea9e88bca15bf7c58b130a05bdd0f367/src/result-async.ts#L237)

#### andThen(f)

> **andThen**\<`U`, `F`\>(`f`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`U`, `E` \| `F`\>

##### Type parameters

• **U**

• **F**

##### Parameters

• **f**

##### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`U`, `E` \| `F`\>

##### Source

[result-async.ts:240](https://github.com/inaiat/resultar/blob/33e0a1c9ea9e88bca15bf7c58b130a05bdd0f367/src/result-async.ts#L240)

***

### finally()

> **finally**(`f`): `DisposableResultAsync`\<`T`, `E`\>

#### Parameters

• **f**

#### Returns

`DisposableResultAsync`\<`T`, `E`\>

#### Source

[result-async.ts:300](https://github.com/inaiat/resultar/blob/33e0a1c9ea9e88bca15bf7c58b130a05bdd0f367/src/result-async.ts#L300)

***

### map()

> **map**\<`X`\>(`f`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`X`, `E`\>

#### Type parameters

• **X**

#### Parameters

• **f**

#### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`X`, `E`\>

#### Source

[result-async.ts:220](https://github.com/inaiat/resultar/blob/33e0a1c9ea9e88bca15bf7c58b130a05bdd0f367/src/result-async.ts#L220)

***

### mapErr()

> **mapErr**\<`U`\>(`f`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `U`\>

#### Type parameters

• **U**

#### Parameters

• **f**

#### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `U`\>

#### Source

[result-async.ts:210](https://github.com/inaiat/resultar/blob/33e0a1c9ea9e88bca15bf7c58b130a05bdd0f367/src/result-async.ts#L210)

***

### match()

> **match**\<`X`\>(`ok`, `_err`): `Promise`\<`X`\>

#### Type parameters

• **X**

#### Parameters

• **ok**

• **\_err**

#### Returns

`Promise`\<`X`\>

#### Source

[result-async.ts:274](https://github.com/inaiat/resultar/blob/33e0a1c9ea9e88bca15bf7c58b130a05bdd0f367/src/result-async.ts#L274)

***

### orElse()

#### orElse(f)

> **orElse**\<`R`\>(`f`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T` \| `InferOkTypes`\<`R`\>, `InferErrTypes`\<`R`\>\>

##### Type parameters

• **R** extends [`Result`](../wiki/Class.Result)\<`unknown`, `unknown`\>

##### Parameters

• **f**

##### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T` \| `InferOkTypes`\<`R`\>, `InferErrTypes`\<`R`\>\>

##### Source

[result-async.ts:255](https://github.com/inaiat/resultar/blob/33e0a1c9ea9e88bca15bf7c58b130a05bdd0f367/src/result-async.ts#L255)

#### orElse(f)

> **orElse**\<`R`\>(`f`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T` \| `InferAsyncOkTypes`\<`R`\>, `InferAsyncErrTypes`\<`R`\>\>

##### Type parameters

• **R** extends [`ResultAsync`](../wiki/Class.ResultAsync)\<`unknown`, `unknown`\>

##### Parameters

• **f**

##### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T` \| `InferAsyncOkTypes`\<`R`\>, `InferAsyncErrTypes`\<`R`\>\>

##### Source

[result-async.ts:258](https://github.com/inaiat/resultar/blob/33e0a1c9ea9e88bca15bf7c58b130a05bdd0f367/src/result-async.ts#L258)

#### orElse(f)

> **orElse**\<`U`, `A`\>(`f`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T` \| `U`, `A`\>

##### Type parameters

• **U**

• **A**

##### Parameters

• **f**

##### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T` \| `U`, `A`\>

##### Source

[result-async.ts:261](https://github.com/inaiat/resultar/blob/33e0a1c9ea9e88bca15bf7c58b130a05bdd0f367/src/result-async.ts#L261)

***

### safeUnwrap()

> **safeUnwrap**(): `AsyncGenerator`\<[`Result`](../wiki/Class.Result)\<`never`, `E`\>, `T`, `unknown`\>

Emulates Rust's `?` operator in `safeTry`'s body. See also `safeTry`.

#### Returns

`AsyncGenerator`\<[`Result`](../wiki/Class.Result)\<`never`, `E`\>, `T`, `unknown`\>

#### Source

[result-async.ts:317](https://github.com/inaiat/resultar/blob/33e0a1c9ea9e88bca15bf7c58b130a05bdd0f367/src/result-async.ts#L317)

***

### tap()

> **tap**(`f`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

#### Parameters

• **f**

#### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

#### Source

[result-async.ts:282](https://github.com/inaiat/resultar/blob/33e0a1c9ea9e88bca15bf7c58b130a05bdd0f367/src/result-async.ts#L282)

***

### then()

> **then**\<`A`, `B`\>(`successCallback`?, `failureCallback`?): `PromiseLike`\<`A` \| `B`\>

#### Type parameters

• **A**

• **B**

#### Parameters

• **successCallback?**

• **failureCallback?**

#### Returns

`PromiseLike`\<`A` \| `B`\>

#### Implementation of

`PromiseLike.then`

#### Source

[result-async.ts:203](https://github.com/inaiat/resultar/blob/33e0a1c9ea9e88bca15bf7c58b130a05bdd0f367/src/result-async.ts#L203)

***

### unwrapOr()

> **unwrapOr**\<`A`\>(`t`): `Promise`\<`T` \| `A`\>

#### Type parameters

• **A**

#### Parameters

• **t**: `A`

#### Returns

`Promise`\<`T` \| `A`\>

#### Source

[result-async.ts:278](https://github.com/inaiat/resultar/blob/33e0a1c9ea9e88bca15bf7c58b130a05bdd0f367/src/result-async.ts#L278)

***

### combine()

#### combine(asyncResultList)

> **`static`** **combine**\<`T`\>(`asyncResultList`): `CombineResultAsyncs`\<`T`\>

##### Type parameters

• **T** extends readonly [[`ResultAsync`](../wiki/Class.ResultAsync)\<`unknown`, `unknown`\>, [`ResultAsync`](../wiki/Class.ResultAsync)\<`unknown`, `unknown`\>]

##### Parameters

• **asyncResultList**: `T`

##### Returns

`CombineResultAsyncs`\<`T`\>

##### Source

[result-async.ts:146](https://github.com/inaiat/resultar/blob/33e0a1c9ea9e88bca15bf7c58b130a05bdd0f367/src/result-async.ts#L146)

#### combine(asyncResultList)

> **`static`** **combine**\<`T`\>(`asyncResultList`): `CombineResultAsyncs`\<`T`\>

##### Type parameters

• **T** extends readonly [`ResultAsync`](../wiki/Class.ResultAsync)\<`unknown`, `unknown`\>[]

##### Parameters

• **asyncResultList**: `T`

##### Returns

`CombineResultAsyncs`\<`T`\>

##### Source

[result-async.ts:149](https://github.com/inaiat/resultar/blob/33e0a1c9ea9e88bca15bf7c58b130a05bdd0f367/src/result-async.ts#L149)

***

### combineWithAllErrors()

#### combineWithAllErrors(asyncResultList)

> **`static`** **combineWithAllErrors**\<`T`\>(`asyncResultList`): `CombineResultsWithAllErrorsArrayAsync`\<`T`\>

##### Type parameters

• **T** extends readonly [[`ResultAsync`](../wiki/Class.ResultAsync)\<`unknown`, `unknown`\>, [`ResultAsync`](../wiki/Class.ResultAsync)\<`unknown`, `unknown`\>]

##### Parameters

• **asyncResultList**: `T`

##### Returns

`CombineResultsWithAllErrorsArrayAsync`\<`T`\>

##### Source

[result-async.ts:158](https://github.com/inaiat/resultar/blob/33e0a1c9ea9e88bca15bf7c58b130a05bdd0f367/src/result-async.ts#L158)

#### combineWithAllErrors(asyncResultList)

> **`static`** **combineWithAllErrors**\<`T`\>(`asyncResultList`): `CombineResultsWithAllErrorsArrayAsync`\<`T`\>

##### Type parameters

• **T** extends readonly [`ResultAsync`](../wiki/Class.ResultAsync)\<`unknown`, `unknown`\>[]

##### Parameters

• **asyncResultList**: `T`

##### Returns

`CombineResultsWithAllErrorsArrayAsync`\<`T`\>

##### Source

[result-async.ts:161](https://github.com/inaiat/resultar/blob/33e0a1c9ea9e88bca15bf7c58b130a05bdd0f367/src/result-async.ts#L161)

***

### errAsync()

> **`static`** **errAsync**\<`T`, `E`\>(`error`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

#### Type parameters

• **T** = `never`

• **E** = `unknown`

#### Parameters

• **error**: `E`

#### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

#### Source

[result-async.ts:125](https://github.com/inaiat/resultar/blob/33e0a1c9ea9e88bca15bf7c58b130a05bdd0f367/src/result-async.ts#L125)

***

### fromPromise()

> **`static`** **fromPromise**\<`T`, `E`\>(`promise`, `errorFn`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

#### Type parameters

• **T**

• **E**

#### Parameters

• **promise**: `PromiseLike`\<`T`\>

• **errorFn**

#### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

#### Source

[result-async.ts:137](https://github.com/inaiat/resultar/blob/33e0a1c9ea9e88bca15bf7c58b130a05bdd0f367/src/result-async.ts#L137)

***

### fromSafePromise()

> **`static`** **fromSafePromise**\<`T`, `E`\>(`promise`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

#### Type parameters

• **T**

• **E** = `never`

#### Parameters

• **promise**: `PromiseLike`\<`T`\>

#### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

#### Source

[result-async.ts:129](https://github.com/inaiat/resultar/blob/33e0a1c9ea9e88bca15bf7c58b130a05bdd0f367/src/result-async.ts#L129)

***

### fromThrowable()

> **`static`** **fromThrowable**\<`A`, `T`, `E`\>(`fn`, `errorFn`?): (...`args`) => [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

Wraps a async function with a try catch, creating a new function with the same
arguments but returning `Ok` if successful, `Err` if the function throws

#### Type parameters

• **A** extends readonly `any`[]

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

> ##### Parameters
>
> • ...**args**: `A`
>
> ##### Returns
>
> [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>
>

#### Source

[result-async.ts:180](https://github.com/inaiat/resultar/blob/33e0a1c9ea9e88bca15bf7c58b130a05bdd0f367/src/result-async.ts#L180)

***

### okAsync()

> **`static`** **okAsync**\<`T`, `E`\>(`value`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

#### Type parameters

• **T**

• **E** = `never`

#### Parameters

• **value**: `T`

#### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

#### Source

[result-async.ts:121](https://github.com/inaiat/resultar/blob/33e0a1c9ea9e88bca15bf7c58b130a05bdd0f367/src/result-async.ts#L121)

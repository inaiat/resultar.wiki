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

[result-async.ts:151](https://github.com/inaiat/resultar/blob/c2279236936f1c27556aa707d729f7cf991781b4/src/result-async.ts#L151)

## Properties

### innerPromise

> **`private`** **`readonly`** **innerPromise**: `Promise`\<[`Result`](../wiki/Class.Result)\<`T`, `E`\>\>

#### Source

[result-async.ts:149](https://github.com/inaiat/resultar/blob/c2279236936f1c27556aa707d729f7cf991781b4/src/result-async.ts#L149)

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

[result-async.ts:186](https://github.com/inaiat/resultar/blob/c2279236936f1c27556aa707d729f7cf991781b4/src/result-async.ts#L186)

#### andThen(f)

> **andThen**\<`R`\>(`f`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`InferAsyncOkTypes`\<`R`\>, `E` \| `InferAsyncErrTypes`\<`R`\>\>

##### Type parameters

• **R** extends [`ResultAsync`](../wiki/Class.ResultAsync)\<`unknown`, `unknown`\>

##### Parameters

• **f**

##### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`InferAsyncOkTypes`\<`R`\>, `E` \| `InferAsyncErrTypes`\<`R`\>\>

##### Source

[result-async.ts:189](https://github.com/inaiat/resultar/blob/c2279236936f1c27556aa707d729f7cf991781b4/src/result-async.ts#L189)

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

[result-async.ts:192](https://github.com/inaiat/resultar/blob/c2279236936f1c27556aa707d729f7cf991781b4/src/result-async.ts#L192)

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

[result-async.ts:172](https://github.com/inaiat/resultar/blob/c2279236936f1c27556aa707d729f7cf991781b4/src/result-async.ts#L172)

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

[result-async.ts:162](https://github.com/inaiat/resultar/blob/c2279236936f1c27556aa707d729f7cf991781b4/src/result-async.ts#L162)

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

[result-async.ts:222](https://github.com/inaiat/resultar/blob/c2279236936f1c27556aa707d729f7cf991781b4/src/result-async.ts#L222)

***

### orElse()

#### orElse(f)

> **orElse**\<`R`\>(`f`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `InferErrTypes`\<`R`\>\>

##### Type parameters

• **R** extends [`Result`](../wiki/Class.Result)\<`T`, `unknown`\>

##### Parameters

• **f**

##### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `InferErrTypes`\<`R`\>\>

##### Source

[result-async.ts:207](https://github.com/inaiat/resultar/blob/c2279236936f1c27556aa707d729f7cf991781b4/src/result-async.ts#L207)

#### orElse(f)

> **orElse**\<`R`\>(`f`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `InferAsyncErrTypes`\<`R`\>\>

##### Type parameters

• **R** extends [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `unknown`\>

##### Parameters

• **f**

##### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `InferAsyncErrTypes`\<`R`\>\>

##### Source

[result-async.ts:208](https://github.com/inaiat/resultar/blob/c2279236936f1c27556aa707d729f7cf991781b4/src/result-async.ts#L208)

#### orElse(f)

> **orElse**\<`A`\>(`f`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `A`\>

##### Type parameters

• **A**

##### Parameters

• **f**

##### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `A`\>

##### Source

[result-async.ts:209](https://github.com/inaiat/resultar/blob/c2279236936f1c27556aa707d729f7cf991781b4/src/result-async.ts#L209)

***

### safeUnwrap()

> **safeUnwrap**(): `AsyncGenerator`\<[`Result`](../wiki/Class.Result)\<`never`, `E`\>, `T`, `unknown`\>

Emulates Rust's `?` operator in `safeTry`'s body. See also `safeTry`.

#### Returns

`AsyncGenerator`\<[`Result`](../wiki/Class.Result)\<`never`, `E`\>, `T`, `unknown`\>

#### Source

[result-async.ts:251](https://github.com/inaiat/resultar/blob/c2279236936f1c27556aa707d729f7cf991781b4/src/result-async.ts#L251)

***

### tap()

> **tap**(`f`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

#### Parameters

• **f**

#### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

#### Source

[result-async.ts:230](https://github.com/inaiat/resultar/blob/c2279236936f1c27556aa707d729f7cf991781b4/src/result-async.ts#L230)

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

[result-async.ts:155](https://github.com/inaiat/resultar/blob/c2279236936f1c27556aa707d729f7cf991781b4/src/result-async.ts#L155)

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

[result-async.ts:226](https://github.com/inaiat/resultar/blob/c2279236936f1c27556aa707d729f7cf991781b4/src/result-async.ts#L226)

***

### combine()

#### combine(asyncResultList)

> **`static`** **combine**\<`T`\>(`asyncResultList`): [`CombineResultAsyncs`](../wiki/Type.CombineResultAsyncs)\<`T`\>

##### Type parameters

• **T** extends readonly [[`ResultAsync`](../wiki/Class.ResultAsync)\<`unknown`, `unknown`\>, [`ResultAsync`](../wiki/Class.ResultAsync)\<`unknown`, `unknown`\>]

##### Parameters

• **asyncResultList**: `T`

##### Returns

[`CombineResultAsyncs`](../wiki/Type.CombineResultAsyncs)\<`T`\>

##### Source

[result-async.ts:123](https://github.com/inaiat/resultar/blob/c2279236936f1c27556aa707d729f7cf991781b4/src/result-async.ts#L123)

#### combine(asyncResultList)

> **`static`** **combine**\<`T`\>(`asyncResultList`): [`CombineResultAsyncs`](../wiki/Type.CombineResultAsyncs)\<`T`\>

##### Type parameters

• **T** extends readonly [`ResultAsync`](../wiki/Class.ResultAsync)\<`unknown`, `unknown`\>[]

##### Parameters

• **asyncResultList**: `T`

##### Returns

[`CombineResultAsyncs`](../wiki/Type.CombineResultAsyncs)\<`T`\>

##### Source

[result-async.ts:126](https://github.com/inaiat/resultar/blob/c2279236936f1c27556aa707d729f7cf991781b4/src/result-async.ts#L126)

***

### combineWithAllErrors()

#### combineWithAllErrors(asyncResultList)

> **`static`** **combineWithAllErrors**\<`T`\>(`asyncResultList`): [`CombineResultsWithAllErrorsArrayAsync`](../wiki/Type.CombineResultsWithAllErrorsArrayAsync)\<`T`\>

##### Type parameters

• **T** extends readonly [[`ResultAsync`](../wiki/Class.ResultAsync)\<`unknown`, `unknown`\>, [`ResultAsync`](../wiki/Class.ResultAsync)\<`unknown`, `unknown`\>]

##### Parameters

• **asyncResultList**: `T`

##### Returns

[`CombineResultsWithAllErrorsArrayAsync`](../wiki/Type.CombineResultsWithAllErrorsArrayAsync)\<`T`\>

##### Source

[result-async.ts:135](https://github.com/inaiat/resultar/blob/c2279236936f1c27556aa707d729f7cf991781b4/src/result-async.ts#L135)

#### combineWithAllErrors(asyncResultList)

> **`static`** **combineWithAllErrors**\<`T`\>(`asyncResultList`): [`CombineResultsWithAllErrorsArrayAsync`](../wiki/Type.CombineResultsWithAllErrorsArrayAsync)\<`T`\>

##### Type parameters

• **T** extends readonly [`ResultAsync`](../wiki/Class.ResultAsync)\<`unknown`, `unknown`\>[]

##### Parameters

• **asyncResultList**: `T`

##### Returns

[`CombineResultsWithAllErrorsArrayAsync`](../wiki/Type.CombineResultsWithAllErrorsArrayAsync)\<`T`\>

##### Source

[result-async.ts:138](https://github.com/inaiat/resultar/blob/c2279236936f1c27556aa707d729f7cf991781b4/src/result-async.ts#L138)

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

[result-async.ts:114](https://github.com/inaiat/resultar/blob/c2279236936f1c27556aa707d729f7cf991781b4/src/result-async.ts#L114)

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

[result-async.ts:106](https://github.com/inaiat/resultar/blob/c2279236936f1c27556aa707d729f7cf991781b4/src/result-async.ts#L106)

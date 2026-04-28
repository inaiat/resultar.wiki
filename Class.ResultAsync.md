[resultar](../wiki/Home) / ResultAsync

# Class: ResultAsync\<T, E\>

Defined in: [result-async.ts:143](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L143)

Represents an asynchronous Result type that wraps a Promise of a Result<T, E>.
This class provides a way to handle asynchronous operations that may succeed with a value of type T
or fail with an error of type E.

## Implements

## Example

```typescript
// Create a successful async result
const okAsync = ResultAsync.okAsync(42);

// Create a failed async result
const errAsync = ResultAsync.errAsync(new Error("Something went wrong"));

// Transform a Promise into a ResultAsync
const resultFromPromise = ResultAsync.fromPromise(
  fetch("https://api.example.com/data"),
  (error) => new Error(`API call failed: ${error}`)
);
```

## Remarks

ResultAsync implements the PromiseLike interface, allowing it to be used with async/await syntax.
It provides various utility methods for transforming and combining results, similar to the Result type,
but operating in an asynchronous context.

The class includes methods for:
- Creating ResultAsync instances (okAsync, errAsync, fromPromise)
- Transforming values (map, mapErr)
- Chaining operations (andThen, orElse)
- Error handling (tapError)
- Conditional branching (if)
- Combining multiple ResultAsync instances (combine, combineWithAllErrors)

## Type Parameters

### T

`T`

The type of the success value

### E

`E`

The type of the error value

## Implements

- `PromiseLike`\<[`Result`](../wiki/TypeAlias.Result)\<`T`, `E`\>\>

## Constructors

### Constructor

> **new ResultAsync**\<`T`, `E`\>(`res`): `ResultAsync`\<`T`, `E`\>

Defined in: [result-async.ts:319](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L319)

#### Parameters

##### res

`Promise`\<[`Result`](../wiki/TypeAlias.Result)\<`T`, `E`\>\>

#### Returns

`ResultAsync`\<`T`, `E`\>

## Methods

### \[asyncIterator\]()

> **\[asyncIterator\]**(): `AsyncGenerator`\<[`Result`](../wiki/TypeAlias.Result)\<`never`, `E`\>, `T`\>

Defined in: [result-async.ts:687](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L687)

#### Returns

`AsyncGenerator`\<[`Result`](../wiki/TypeAlias.Result)\<`never`, `E`\>, `T`\>

***

### andThen()

#### Call Signature

> **andThen**\<`R`\>(`f`): `ResultAsync`\<`InferOkTypes`\<`R`\>, `E` \| `InferErrTypes`\<`R`\>\>

Defined in: [result-async.ts:381](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L381)

##### Type Parameters

###### R

`R` *extends* [`Result`](../wiki/TypeAlias.Result)\<`unknown`, `unknown`\>

##### Parameters

###### f

(`t`) => `R`

##### Returns

`ResultAsync`\<`InferOkTypes`\<`R`\>, `E` \| `InferErrTypes`\<`R`\>\>

#### Call Signature

> **andThen**\<`R`\>(`f`): `ResultAsync`\<`InferAsyncOkTypes`\<`R`\>, `E` \| `InferAsyncErrTypes`\<`R`\>\>

Defined in: [result-async.ts:384](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L384)

##### Type Parameters

###### R

`R` *extends* `ResultAsync`\<`unknown`, `unknown`\>

##### Parameters

###### f

(`t`) => `R`

##### Returns

`ResultAsync`\<`InferAsyncOkTypes`\<`R`\>, `E` \| `InferAsyncErrTypes`\<`R`\>\>

#### Call Signature

> **andThen**\<`U`, `F`\>(`f`): `ResultAsync`\<`U`, `E` \| `F`\>

Defined in: [result-async.ts:387](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L387)

##### Type Parameters

###### U

`U`

###### F

`F`

##### Parameters

###### f

(`t`) => [`Result`](../wiki/TypeAlias.Result)\<`U`, `F`\> \| `ResultAsync`\<`U`, `F`\>

##### Returns

`ResultAsync`\<`U`, `E` \| `F`\>

***

### catchTag()

#### Call Signature

> **catchTag**\<`Tag`, `R`\>(`tag`, `f`): `ResultAsync`\<`T` \| `InferOkTypes`\<`R`\>, `Exclude`\<`E`, \{ `_tag`: `Tag`; \}\> \| `InferErrTypes`\<`R`\>\>

Defined in: [result-async.ts:445](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L445)

##### Type Parameters

###### Tag

`Tag` *extends* `string`

###### R

`R` *extends* [`Result`](../wiki/TypeAlias.Result)\<`unknown`, `unknown`\>

##### Parameters

###### tag

`Tag`

###### f

(`error`) => `R`

##### Returns

`ResultAsync`\<`T` \| `InferOkTypes`\<`R`\>, `Exclude`\<`E`, \{ `_tag`: `Tag`; \}\> \| `InferErrTypes`\<`R`\>\>

#### Call Signature

> **catchTag**\<`Tag`, `R`\>(`tag`, `f`): `ResultAsync`\<`T` \| `InferAsyncOkTypes`\<`R`\>, `Exclude`\<`E`, \{ `_tag`: `Tag`; \}\> \| `InferAsyncErrTypes`\<`R`\>\>

Defined in: [result-async.ts:449](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L449)

##### Type Parameters

###### Tag

`Tag` *extends* `string`

###### R

`R` *extends* `ResultAsync`\<`unknown`, `unknown`\>

##### Parameters

###### tag

`Tag`

###### f

(`error`) => `R`

##### Returns

`ResultAsync`\<`T` \| `InferAsyncOkTypes`\<`R`\>, `Exclude`\<`E`, \{ `_tag`: `Tag`; \}\> \| `InferAsyncErrTypes`\<`R`\>\>

#### Call Signature

> **catchTag**\<`U`, `F`, `Tag`\>(`tag`, `f`): `ResultAsync`\<`T` \| `U`, `F` \| `Exclude`\<`E`, \{ `_tag`: `Tag`; \}\>\>

Defined in: [result-async.ts:453](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L453)

##### Type Parameters

###### U

`U`

###### F

`F`

###### Tag

`Tag` *extends* `string`

##### Parameters

###### tag

`Tag`

###### f

(`error`) => [`Result`](../wiki/TypeAlias.Result)\<`U`, `F`\> \| `ResultAsync`\<`U`, `F`\>

##### Returns

`ResultAsync`\<`T` \| `U`, `F` \| `Exclude`\<`E`, \{ `_tag`: `Tag`; \}\>\>

***

### catchTags()

> **catchTags**\<`Handlers`\>(`handlers`): `ResultAsync`\<`T` \| `HandlerOk`\<`CatchTagHandlerResult`\<`Handlers`\>\>, `Exclude`\<`E`, \{ `_tag`: keyof `Handlers` & `string`; \}\> \| `HandlerErr`\<`CatchTagHandlerResult`\<`Handlers`\>\>\>

Defined in: [result-async.ts:477](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L477)

#### Type Parameters

##### Handlers

`Handlers` *extends* `object`

#### Parameters

##### handlers

`Handlers` & `CatchTagHandlers`\<`E`, `Handlers`\>

#### Returns

`ResultAsync`\<`T` \| `HandlerOk`\<`CatchTagHandlerResult`\<`Handlers`\>\>, `Exclude`\<`E`, \{ `_tag`: keyof `Handlers` & `string`; \}\> \| `HandlerErr`\<`CatchTagHandlerResult`\<`Handlers`\>\>\>

***

### filterOrElse()

#### Call Signature

> **filterOrElse**\<`U`, `F`\>(`predicate`, `onFalse`): `ResultAsync`\<`U`, `E` \| `F`\>

Defined in: [result-async.ts:354](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L354)

##### Type Parameters

###### U

`U`

###### F

`F`

##### Parameters

###### predicate

(`value`) => `value is U`

###### onFalse

(`value`) => `F` \| `Promise`\<`F`\>

##### Returns

`ResultAsync`\<`U`, `E` \| `F`\>

#### Call Signature

> **filterOrElse**\<`F`\>(`predicate`, `onFalse`): `ResultAsync`\<`T`, `E` \| `F`\>

Defined in: [result-async.ts:358](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L358)

##### Type Parameters

###### F

`F`

##### Parameters

###### predicate

(`value`) => `boolean` \| `Promise`\<`boolean`\>

###### onFalse

(`value`) => `F` \| `Promise`\<`F`\>

##### Returns

`ResultAsync`\<`T`, `E` \| `F`\>

***

### if()

> **if**(`fCondition`): `object`

Defined in: [result-async.ts:401](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L401)

#### Parameters

##### fCondition

(`t`) => `boolean`

#### Returns

`object`

##### true

> **true**: \<`X1`, `Y1`\>(`fTrue`) => `object`

###### Type Parameters

###### X1

`X1`

###### Y1

`Y1`

###### Parameters

###### fTrue

(`t`) => `ResultAsync`\<`X1`, `Y1`\>

###### Returns

`object`

###### false

> **false**: \<`X2`, `Y2`\>(`fFalse`) => `ResultAsync`\<`X1` \| `X2`, `E` \| `Y1` \| `Y2`\>

###### Type Parameters

###### X2

`X2`

###### Y2

`Y2`

###### Parameters

###### fFalse

(`t`) => `ResultAsync`\<`X2`, `Y2`\>

###### Returns

`ResultAsync`\<`X1` \| `X2`, `E` \| `Y1` \| `Y2`\>

***

### log()

> **log**(`f`): `ResultAsync`\<`T`, `E`\>

Defined in: [result-async.ts:611](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L611)

Runs a side effect for either variant and preserves the original async result.

For `Ok`, the callback receives `(value, undefined)`.
For `Err`, the callback receives `(undefined, error)`.
Callback errors and rejected callback promises are intentionally ignored.

Use `map`, `mapErr`, `andThen`, or `orElse` when the callback should
transform the result.

#### Parameters

##### f

(`t?`, `e?`) => `void` \| `Promise`\<`void`\>

#### Returns

`ResultAsync`\<`T`, `E`\>

***

### map()

> **map**\<`X`\>(`f`): `ResultAsync`\<`X`, `E`\>

Defined in: [result-async.ts:342](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L342)

#### Type Parameters

##### X

`X`

#### Parameters

##### f

(`t`) => `X` \| `Promise`\<`X`\>

#### Returns

`ResultAsync`\<`X`, `E`\>

***

### mapErr()

> **mapErr**\<`U`\>(`f`): `ResultAsync`\<`T`, `U`\>

Defined in: [result-async.ts:330](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L330)

#### Type Parameters

##### U

`U`

#### Parameters

##### f

(`t`) => `U` \| `Promise`\<`U`\>

#### Returns

`ResultAsync`\<`T`, `U`\>

***

### match()

> **match**\<`A`, `B`\>(`ok`, `fnErr`): `Promise`\<`A` \| `B`\>

Defined in: [result-async.ts:510](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L510)

#### Type Parameters

##### A

`A`

##### B

`B` = `A`

#### Parameters

##### ok

(`t`) => `A`

##### fnErr

(`e`) => `B`

#### Returns

`Promise`\<`A` \| `B`\>

***

### matchTags()

> **matchTags**\<`A`, `Handlers`\>(`ok`, `handlers`): `Promise`\<`A` \| `MatchTagHandlerResult`\<`Handlers`\>\>

Defined in: [result-async.ts:514](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L514)

#### Type Parameters

##### A

`A`

##### Handlers

`Handlers` *extends* `object`

#### Parameters

##### ok

(`t`) => `A`

##### handlers

`Handlers` & `{ readonly [Tag in string]: (error: Extract<E, { _tag: Tag }>) => unknown }` & \[`Exclude`\<`Extract`\<`E`, `Error`\>, `TaggedErrorValue`\>\] *extends* \[`never`\] ? `object` : `object` & \{ readonly \[Tag in string \| number \| symbol\]: Tag extends ErrorTagsOf\<E\> \| "Error" ? Handlers\[Tag\] : never \}

#### Returns

`Promise`\<`A` \| `MatchTagHandlerResult`\<`Handlers`\>\>

***

### matchTagsPartial()

> **matchTagsPartial**\<`A`, `B`, `Handlers`\>(`ok`, `handlers`, `fallback`): `Promise`\<`A` \| `B` \| `MatchTagHandlerResult`\<`Handlers`\>\>

Defined in: [result-async.ts:544](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L544)

#### Type Parameters

##### A

`A`

##### B

`B`

##### Handlers

`Handlers` *extends* `object`

#### Parameters

##### ok

(`t`) => `A`

##### handlers

`Handlers` & `PartialMatchTagHandlers`\<`E`, `Handlers`\>

##### fallback

(`error`) => `B`

#### Returns

`Promise`\<`A` \| `B` \| `MatchTagHandlerResult`\<`Handlers`\>\>

***

### orElse()

#### Call Signature

> **orElse**\<`R`\>(`f`): `ResultAsync`\<`T` \| `InferOkTypes`\<`R`\>, `InferErrTypes`\<`R`\>\>

Defined in: [result-async.ts:425](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L425)

##### Type Parameters

###### R

`R` *extends* [`Result`](../wiki/TypeAlias.Result)\<`unknown`, `unknown`\>

##### Parameters

###### f

(`e`) => `R`

##### Returns

`ResultAsync`\<`T` \| `InferOkTypes`\<`R`\>, `InferErrTypes`\<`R`\>\>

#### Call Signature

> **orElse**\<`R`\>(`f`): `ResultAsync`\<`T` \| `InferAsyncOkTypes`\<`R`\>, `InferAsyncErrTypes`\<`R`\>\>

Defined in: [result-async.ts:428](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L428)

##### Type Parameters

###### R

`R` *extends* `ResultAsync`\<`unknown`, `unknown`\>

##### Parameters

###### f

(`e`) => `R`

##### Returns

`ResultAsync`\<`T` \| `InferAsyncOkTypes`\<`R`\>, `InferAsyncErrTypes`\<`R`\>\>

#### Call Signature

> **orElse**\<`U`, `A`\>(`f`): `ResultAsync`\<`T` \| `U`, `A`\>

Defined in: [result-async.ts:431](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L431)

##### Type Parameters

###### U

`U`

###### A

`A`

##### Parameters

###### f

(`e`) => [`Result`](../wiki/TypeAlias.Result)\<`U`, `A`\> \| `ResultAsync`\<`U`, `A`\>

##### Returns

`ResultAsync`\<`T` \| `U`, `A`\>

***

### pipe()

#### Call Signature

> **pipe**\<`A`\>(`ab`): `A`

Defined in: [result-async.ts:582](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L582)

##### Type Parameters

###### A

`A`

##### Parameters

###### ab

`PipeFn`\<`ResultAsync`\<`T`, `E`\>, `A`\>

##### Returns

`A`

#### Call Signature

> **pipe**\<`A`, `B`\>(`ab`, `bc`): `B`

Defined in: [result-async.ts:583](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L583)

##### Type Parameters

###### A

`A`

###### B

`B`

##### Parameters

###### ab

`PipeFn`\<`ResultAsync`\<`T`, `E`\>, `A`\>

###### bc

`PipeFn`\<`A`, `B`\>

##### Returns

`B`

#### Call Signature

> **pipe**\<`A`, `B`, `C`\>(`ab`, `bc`, `cd`): `C`

Defined in: [result-async.ts:584](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L584)

##### Type Parameters

###### A

`A`

###### B

`B`

###### C

`C`

##### Parameters

###### ab

`PipeFn`\<`ResultAsync`\<`T`, `E`\>, `A`\>

###### bc

`PipeFn`\<`A`, `B`\>

###### cd

`PipeFn`\<`B`, `C`\>

##### Returns

`C`

***

### tap()

> **tap**(`f`): `ResultAsync`\<`T`, `E`\>

Defined in: [result-async.ts:641](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L641)

Runs a side effect only for the `Ok` variant and preserves the original async result.

Callback errors and rejected callback promises are intentionally ignored.
Use `map` or `andThen` when the callback should transform the value.

#### Parameters

##### f

(`t`) => `void` \| `Promise`\<`void`\>

#### Returns

`ResultAsync`\<`T`, `E`\>

***

### tapError()

> **tapError**(`f`): `ResultAsync`\<`T`, `E`\>

Defined in: [result-async.ts:665](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L665)

Runs a side effect only for the `Err` variant and preserves the original async result.

Callback errors and rejected callback promises are intentionally ignored.
Use `mapErr` or `orElse` when the callback should transform the error.

#### Parameters

##### f

(`e`) => `void` \| `Promise`\<`void`\>

#### Returns

`ResultAsync`\<`T`, `E`\>

***

### then()

> **then**\<`A`, `B`\>(`successCallback?`, `failureCallback?`): `PromiseLike`\<`A` \| `B`\>

Defined in: [result-async.ts:323](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L323)

Attaches callbacks for the resolution and/or rejection of the Promise.

#### Type Parameters

##### A

`A`

##### B

`B`

#### Parameters

##### successCallback?

(`res`) => `A` \| `PromiseLike`\<`A`\>

##### failureCallback?

(`reason`) => `B` \| `PromiseLike`\<`B`\>

#### Returns

`PromiseLike`\<`A` \| `B`\>

A Promise for the completion of which ever callback is executed.

#### Implementation of

`PromiseLike.then`

***

### toAsyncDisposable()

> **toAsyncDisposable**(`f`): [`DisposableResultAsync`](../wiki/Class.DisposableResultAsync)\<`T`, `E`\>

Defined in: [result-async.ts:683](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L683)

#### Parameters

##### f

`ResultAsyncFinalizer`\<`T`, `E`\>

#### Returns

[`DisposableResultAsync`](../wiki/Class.DisposableResultAsync)\<`T`, `E`\>

***

### unwrapOr()

> **unwrapOr**\<`A`\>(`t`): `Promise`\<`T` \| `A`\>

Defined in: [result-async.ts:574](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L574)

#### Type Parameters

##### A

`A`

#### Parameters

##### t

`A`

#### Returns

`Promise`\<`T` \| `A`\>

***

### unwrapOrThrow()

> **unwrapOrThrow**(): `Promise`\<`T`\>

Defined in: [result-async.ts:578](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L578)

#### Returns

`Promise`\<`T`\>

***

### combine()

#### Call Signature

> `static` **combine**\<`T`\>(`this`, `asyncResultList`): `CombineResultAsyncs`\<`T`\>

Defined in: [result-async.ts:260](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L260)

##### Type Parameters

###### T

`T` *extends* readonly \[`ResultAsync`\<`unknown`, `unknown`\>, `ResultAsync`\<`unknown`, `unknown`\>\]

##### Parameters

###### this

`void`

###### asyncResultList

`T`

##### Returns

`CombineResultAsyncs`\<`T`\>

#### Call Signature

> `static` **combine**\<`T`\>(`this`, `asyncResultList`): `CombineResultAsyncs`\<`T`\>

Defined in: [result-async.ts:263](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L263)

##### Type Parameters

###### T

`T` *extends* readonly `ResultAsync`\<`unknown`, `unknown`\>[]

##### Parameters

###### this

`void`

###### asyncResultList

`T`

##### Returns

`CombineResultAsyncs`\<`T`\>

***

### combineWithAllErrors()

#### Call Signature

> `static` **combineWithAllErrors**\<`T`\>(`this`, `asyncResultList`): `CombineResultsWithAllErrorsArrayAsync`\<`T`\>

Defined in: [result-async.ts:274](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L274)

##### Type Parameters

###### T

`T` *extends* readonly \[`ResultAsync`\<`unknown`, `unknown`\>, `ResultAsync`\<`unknown`, `unknown`\>\]

##### Parameters

###### this

`void`

###### asyncResultList

`T`

##### Returns

`CombineResultsWithAllErrorsArrayAsync`\<`T`\>

#### Call Signature

> `static` **combineWithAllErrors**\<`T`\>(`this`, `asyncResultList`): `CombineResultsWithAllErrorsArrayAsync`\<`T`\>

Defined in: [result-async.ts:277](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L277)

##### Type Parameters

###### T

`T` *extends* readonly `ResultAsync`\<`unknown`, `unknown`\>[]

##### Parameters

###### this

`void`

###### asyncResultList

`T`

##### Returns

`CombineResultsWithAllErrorsArrayAsync`\<`T`\>

***

### errAsync()

#### Call Signature

> `static` **errAsync**\<`T`, `E`\>(`this`, `err`): `ResultAsync`\<`T`, `E`\>

Defined in: [result-async.ts:171](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L171)

Returns a ResultAsync instance that is immediately resolved with a Result.err(error).

##### Type Parameters

###### T

`T` = `never`

###### E

`E` = `unknown`

##### Parameters

###### this

`void`

###### err

`E`

##### Returns

`ResultAsync`\<`T`, `E`\>

A ResultAsync instance with the given error and value type T.

#### Call Signature

> `static` **errAsync**\<`T`\>(`this`, `err`): `ResultAsync`\<`T`, `void`\>

Defined in: [result-async.ts:172](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L172)

Returns a ResultAsync instance that is immediately resolved with a Result.err(error).

##### Type Parameters

###### T

`T` = `never`

##### Parameters

###### this

`void`

###### err

`void`

##### Returns

`ResultAsync`\<`T`, `void`\>

A ResultAsync instance with the given error and value type T.

***

### fromPromise()

> `static` **fromPromise**\<`T`, `E`\>(`this`, `promise`, `errorFn`): `ResultAsync`\<`T`, `E`\>

Defined in: [result-async.ts:243](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L243)

Returns a ResultAsync instance that is resolved with a Result.ok(value) or Result.err(error)
based on the provided promise.

#### Type Parameters

##### T

`T`

##### E

`E`

#### Parameters

##### this

`void`

##### promise

`PromiseLike`\<`T`\>

The promise to be wrapped in a ResultAsync.

##### errorFn

(`e`) => `E`

A function that transforms the error from the promise into the error type E.

#### Returns

`ResultAsync`\<`T`, `E`\>

A ResultAsync instance with the given promise and error type E.

***

### fromSafePromise()

> `static` **fromSafePromise**\<`T`, `E`\>(`this`, `promise`): `ResultAsync`\<`T`, `E`\>

Defined in: [result-async.ts:228](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L228)

Returns a ResultAsync instance that is resolved with a Result.ok(value) or Result.err(error)
based on the provided promise.

#### Type Parameters

##### T

`T`

##### E

`E` = `never`

#### Parameters

##### this

`void`

##### promise

`PromiseLike`\<`T`\>

The promise to be wrapped in a ResultAsync.

#### Returns

`ResultAsync`\<`T`, `E`\>

A ResultAsync instance with the given promise and error type E.

***

### fromThrowable()

> `static` **fromThrowable**\<`A`, `T`, `E`\>(`this`, `fn`, `errorFn?`): (...`args`) => `ResultAsync`\<`T`, `E`\>

Defined in: [result-async.ts:298](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L298)

Wraps a async function with a try catch, creating a new function with the same
arguments but returning `Ok` if successful, `Err` if the function throws

#### Type Parameters

##### A

`A` *extends* readonly `unknown`[]

##### T

`T`

##### E

`E`

#### Parameters

##### this

`void`

##### fn

(...`args`) => `Promise`\<`T`\>

function to wrap with ok on success or err on failure

##### errorFn?

(`err`) => `E`

when an error is thrown, this will wrap the error result if provided

#### Returns

a new function that returns a `ResultAsync`

(...`args`) => `ResultAsync`\<`T`, `E`\>

***

### okAsync()

#### Call Signature

> `static` **okAsync**\<`T`, `E`\>(`this`, `value`): `ResultAsync`\<`T`, `E`\>

Defined in: [result-async.ts:150](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L150)

Returns a ResultAsync instance that is immediately resolved with a Result.ok(value).

##### Type Parameters

###### T

`T`

###### E

`E` = `never`

##### Parameters

###### this

`void`

###### value

`T`

The value to be wrapped in a Result.ok.

##### Returns

`ResultAsync`\<`T`, `E`\>

A ResultAsync instance with the given value and error type E.

#### Call Signature

> `static` **okAsync**\<`E`\>(`this`, `value`): `ResultAsync`\<`void`, `E`\>

Defined in: [result-async.ts:151](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L151)

Returns a ResultAsync instance that is immediately resolved with a Result.ok(value).

##### Type Parameters

###### E

`E` = `never`

##### Parameters

###### this

`void`

###### value

`void`

The value to be wrapped in a Result.ok.

##### Returns

`ResultAsync`\<`void`, `E`\>

A ResultAsync instance with the given value and error type E.

***

### tryCatch()

#### Call Signature

> `static` **tryCatch**\<`T`\>(`this`, `fn`): `ResultAsync`\<`T`, `unknown`\>

Defined in: [result-async.ts:198](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L198)

Creates a ResultAsync from a Promise, catching any errors that occur during its execution.

##### Type Parameters

###### T

`T`

##### Parameters

###### this

`void`

###### fn

`Promise`\<`T`\> \| (() => `Promise`\<`T`\>)

The Promise or a function returning a Promise to be wrapped in a ResultAsync.

##### Returns

`ResultAsync`\<`T`, `unknown`\>

A ResultAsync that will resolve to Ok with the promise's value if successful,
         or Err with either the transformed error (if errorFn is provided) or the original error.

##### Example

```typescript
// Without error transformer
const result = ResultAsync.tryCatch(Promise.resolve(42));

// With error transformer
const result = ResultAsync.tryCatch(
  fetch('https://api.example.com'),
  (error) => new CustomError('API request failed')
);
```

#### Call Signature

> `static` **tryCatch**\<`T`, `E`\>(`this`, `fn`, `errorFn`): `ResultAsync`\<`T`, `E`\>

Defined in: [result-async.ts:199](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L199)

Creates a ResultAsync from a Promise, catching any errors that occur during its execution.

##### Type Parameters

###### T

`T`

###### E

`E`

##### Parameters

###### this

`void`

###### fn

`Promise`\<`T`\> \| (() => `Promise`\<`T`\>)

The Promise or a function returning a Promise to be wrapped in a ResultAsync.

###### errorFn

(`e`) => `E`

Optional function to transform the caught error into a specific error type.
                 If not provided, the original error will be used.

##### Returns

`ResultAsync`\<`T`, `E`\>

A ResultAsync that will resolve to Ok with the promise's value if successful,
         or Err with either the transformed error (if errorFn is provided) or the original error.

##### Example

```typescript
// Without error transformer
const result = ResultAsync.tryCatch(Promise.resolve(42));

// With error transformer
const result = ResultAsync.tryCatch(
  fetch('https://api.example.com'),
  (error) => new CustomError('API request failed')
);
```

***

### unitAsync()

> `static` **unitAsync**\<`E`\>(`this`): `ResultAsync`\<`undefined`, `E`\>

Defined in: [result-async.ts:161](https://github.com/inaiat/resultar/blob/6791033d4d52a585f17984edf94ab7edb9a059bb/src/result-async.ts#L161)

Returns a ResultAsync that is immediately resolved with a Result.ok(undefined) value.

#### Type Parameters

##### E

`E` = `never`

#### Parameters

##### this

`void`

#### Returns

`ResultAsync`\<`undefined`, `E`\>

A ResultAsync instance with undefined as the value type and E as the error type.

[resultar](../wiki/Home) / ResultAsync

# Class: ResultAsync\<T, E\>

Defined in: [result-async.ts:67](https://github.com/inaiat/resultar/blob/1e675570c6475b4c38b4c8260c72889fa9b750c5/src/result-async.ts#L67)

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

• **T**

The type of the success value

• **E**

The type of the error value

## Implements

- `PromiseLike`\<[`Result`](../wiki/Class.Result)\<`T`, `E`\>\>

## Constructors

### new ResultAsync()

> **new ResultAsync**\<`T`, `E`\>(`res`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

Defined in: [result-async.ts:223](https://github.com/inaiat/resultar/blob/1e675570c6475b4c38b4c8260c72889fa9b750c5/src/result-async.ts#L223)

#### Parameters

##### res

`Promise`\<[`Result`](../wiki/Class.Result)\<`T`, `E`\>\>

#### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

## Methods

### \[asyncIterator\]()

> **\[asyncIterator\]**(): `AsyncGenerator`\<[`Result`](../wiki/Class.Result)\<`never`, `E`\>, `T`\>

Defined in: [result-async.ts:420](https://github.com/inaiat/resultar/blob/1e675570c6475b4c38b4c8260c72889fa9b750c5/src/result-async.ts#L420)

#### Returns

`AsyncGenerator`\<[`Result`](../wiki/Class.Result)\<`never`, `E`\>, `T`\>

***

### andThen()

#### Call Signature

> **andThen**\<`R`\>(`f`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`InferOkTypes`\<`R`\>, `E` \| `InferErrTypes`\<`R`\>\>

Defined in: [result-async.ts:258](https://github.com/inaiat/resultar/blob/1e675570c6475b4c38b4c8260c72889fa9b750c5/src/result-async.ts#L258)

##### Type Parameters

• **R** *extends* [`Result`](../wiki/Class.Result)\<`unknown`, `unknown`\>

##### Parameters

###### f

(`t`) => `R`

##### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`InferOkTypes`\<`R`\>, `E` \| `InferErrTypes`\<`R`\>\>

#### Call Signature

> **andThen**\<`R`\>(`f`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`InferAsyncOkTypes`\<`R`\>, `E` \| `InferAsyncErrTypes`\<`R`\>\>

Defined in: [result-async.ts:261](https://github.com/inaiat/resultar/blob/1e675570c6475b4c38b4c8260c72889fa9b750c5/src/result-async.ts#L261)

##### Type Parameters

• **R** *extends* [`ResultAsync`](../wiki/Class.ResultAsync)\<`unknown`, `unknown`\>

##### Parameters

###### f

(`t`) => `R`

##### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`InferAsyncOkTypes`\<`R`\>, `E` \| `InferAsyncErrTypes`\<`R`\>\>

#### Call Signature

> **andThen**\<`U`, `F`\>(`f`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`U`, `E` \| `F`\>

Defined in: [result-async.ts:264](https://github.com/inaiat/resultar/blob/1e675570c6475b4c38b4c8260c72889fa9b750c5/src/result-async.ts#L264)

##### Type Parameters

• **U**

• **F**

##### Parameters

###### f

(`t`) => [`Result`](../wiki/Class.Result)\<`U`, `F`\> \| [`ResultAsync`](../wiki/Class.ResultAsync)\<`U`, `F`\>

##### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`U`, `E` \| `F`\>

***

### finally()

> **finally**(`f`): `DisposableResultAsync`\<`T`, `E`\>

Defined in: [result-async.ts:405](https://github.com/inaiat/resultar/blob/1e675570c6475b4c38b4c8260c72889fa9b750c5/src/result-async.ts#L405)

#### Parameters

##### f

(`value`, `error`) => `void`

#### Returns

`DisposableResultAsync`\<`T`, `E`\>

***

### if()

> **if**(`fCondition`): `object`

Defined in: [result-async.ts:281](https://github.com/inaiat/resultar/blob/1e675570c6475b4c38b4c8260c72889fa9b750c5/src/result-async.ts#L281)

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

(`t`) => [`ResultAsync`](../wiki/Class.ResultAsync)\<`X1`, `Y1`\>

###### Returns

`object`

###### false()

> **false**: \<`X2`, `Y2`\>(`fFalse`) => [`ResultAsync`](../wiki/Class.ResultAsync)\<`X1` \| `X2`, `E` \| `Y1` \| `Y2`\>

###### Type Parameters

• **X2**

• **Y2**

###### Parameters

###### fFalse

(`t`) => [`ResultAsync`](../wiki/Class.ResultAsync)\<`X2`, `Y2`\>

###### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`X1` \| `X2`, `E` \| `Y1` \| `Y2`\>

***

### log()

> **log**(`f`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

Defined in: [result-async.ts:340](https://github.com/inaiat/resultar/blob/1e675570c6475b4c38b4c8260c72889fa9b750c5/src/result-async.ts#L340)

Performs a side effect for the `Ok` variant of `ResultAsync`.
This function can be used for control flow based on result values.

#### Parameters

##### f

(`t`?, `e`?) => `void` \| `Promise`\<`void`\>

The function to call if the result is `Ok`

#### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

`self` if the result is `Err`, otherwise the result of `f`

***

### map()

> **map**\<`X`\>(`f`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`X`, `E`\>

Defined in: [result-async.ts:244](https://github.com/inaiat/resultar/blob/1e675570c6475b4c38b4c8260c72889fa9b750c5/src/result-async.ts#L244)

#### Type Parameters

• **X**

#### Parameters

##### f

(`t`) => `X` \| `Promise`\<`X`\>

#### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`X`, `E`\>

***

### mapErr()

> **mapErr**\<`U`\>(`f`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `U`\>

Defined in: [result-async.ts:234](https://github.com/inaiat/resultar/blob/1e675570c6475b4c38b4c8260c72889fa9b750c5/src/result-async.ts#L234)

#### Type Parameters

• **U**

#### Parameters

##### f

(`t`) => `U` \| `Promise`\<`U`\>

#### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `U`\>

***

### match()

> **match**\<`A`, `B`\>(`ok`, `fnErr`): `Promise`\<`A` \| `B`\>

Defined in: [result-async.ts:322](https://github.com/inaiat/resultar/blob/1e675570c6475b4c38b4c8260c72889fa9b750c5/src/result-async.ts#L322)

#### Type Parameters

• **A**

• **B** = `A`

#### Parameters

##### ok

(`t`) => `A`

##### fnErr

(`e`) => `B`

#### Returns

`Promise`\<`A` \| `B`\>

***

### orElse()

#### Call Signature

> **orElse**\<`R`\>(`f`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T` \| `InferOkTypes`\<`R`\>, `InferErrTypes`\<`R`\>\>

Defined in: [result-async.ts:301](https://github.com/inaiat/resultar/blob/1e675570c6475b4c38b4c8260c72889fa9b750c5/src/result-async.ts#L301)

##### Type Parameters

• **R** *extends* [`Result`](../wiki/Class.Result)\<`unknown`, `unknown`\>

##### Parameters

###### f

(`e`) => `R`

##### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T` \| `InferOkTypes`\<`R`\>, `InferErrTypes`\<`R`\>\>

#### Call Signature

> **orElse**\<`R`\>(`f`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T` \| `InferAsyncOkTypes`\<`R`\>, `InferAsyncErrTypes`\<`R`\>\>

Defined in: [result-async.ts:304](https://github.com/inaiat/resultar/blob/1e675570c6475b4c38b4c8260c72889fa9b750c5/src/result-async.ts#L304)

##### Type Parameters

• **R** *extends* [`ResultAsync`](../wiki/Class.ResultAsync)\<`unknown`, `unknown`\>

##### Parameters

###### f

(`e`) => `R`

##### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T` \| `InferAsyncOkTypes`\<`R`\>, `InferAsyncErrTypes`\<`R`\>\>

#### Call Signature

> **orElse**\<`U`, `A`\>(`f`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T` \| `U`, `A`\>

Defined in: [result-async.ts:307](https://github.com/inaiat/resultar/blob/1e675570c6475b4c38b4c8260c72889fa9b750c5/src/result-async.ts#L307)

##### Type Parameters

• **U**

• **A**

##### Parameters

###### f

(`e`) => [`Result`](../wiki/Class.Result)\<`U`, `A`\> \| [`ResultAsync`](../wiki/Class.ResultAsync)\<`U`, `A`\>

##### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T` \| `U`, `A`\>

***

### ~~safeUnwrap()~~

> **safeUnwrap**(): `AsyncGenerator`\<[`Result`](../wiki/Class.Result)\<`never`, `E`\>, `T`\>

Defined in: [result-async.ts:442](https://github.com/inaiat/resultar/blob/1e675570c6475b4c38b4c8260c72889fa9b750c5/src/result-async.ts#L442)

#### Returns

`AsyncGenerator`\<[`Result`](../wiki/Class.Result)\<`never`, `E`\>, `T`\>

#### Deprecated

will be removed in 2.0.0.

You can use `safeTry` without this method.

#### Example

```typescript
safeTry(async function* () {
  const okValue = yield* yourResult
})
```
Emulates Rust's `?` operator in `safeTry`'s body. See also `safeTry`.

***

### tap()

> **tap**(`f`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

Defined in: [result-async.ts:366](https://github.com/inaiat/resultar/blob/1e675570c6475b4c38b4c8260c72889fa9b750c5/src/result-async.ts#L366)

Performs a side effect for the `Ok` variant of `ResultAsync`.
This function can be used for control flow based on result values.

#### Parameters

##### f

(`t`) => `void` \| `Promise`\<`void`\>

The function to call if the result is `Ok`

#### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

`self` if the result is `Err`, otherwise the result of `f`

***

### tapError()

> **tapError**(`f`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

Defined in: [result-async.ts:389](https://github.com/inaiat/resultar/blob/1e675570c6475b4c38b4c8260c72889fa9b750c5/src/result-async.ts#L389)

Performs a side effect for the `Err` variant of `ResultAsync`.
This function can be used for control flow based on result values.

#### Parameters

##### f

(`e`) => `void` \| `Promise`\<`void`\>

The function to call if the result is `Err`

#### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

`self` if the result is `Ok`, otherwise the result of `f`

#### Example

```ts

```

***

### then()

> **then**\<`A`, `B`\>(`successCallback`?, `failureCallback`?): `PromiseLike`\<`A` \| `B`\>

Defined in: [result-async.ts:227](https://github.com/inaiat/resultar/blob/1e675570c6475b4c38b4c8260c72889fa9b750c5/src/result-async.ts#L227)

Attaches callbacks for the resolution and/or rejection of the Promise.

#### Type Parameters

• **A**

• **B**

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

### unwrapOr()

> **unwrapOr**\<`A`\>(`t`): `Promise`\<`T` \| `A`\>

Defined in: [result-async.ts:326](https://github.com/inaiat/resultar/blob/1e675570c6475b4c38b4c8260c72889fa9b750c5/src/result-async.ts#L326)

#### Type Parameters

• **A**

#### Parameters

##### t

`A`

#### Returns

`Promise`\<`T` \| `A`\>

***

### unwrapOrThrow()

> **unwrapOrThrow**(): `Promise`\<`T`\>

Defined in: [result-async.ts:330](https://github.com/inaiat/resultar/blob/1e675570c6475b4c38b4c8260c72889fa9b750c5/src/result-async.ts#L330)

#### Returns

`Promise`\<`T`\>

***

### combine()

#### Call Signature

> `static` **combine**\<`T`\>(`asyncResultList`): `CombineResultAsyncs`\<`T`\>

Defined in: [result-async.ts:168](https://github.com/inaiat/resultar/blob/1e675570c6475b4c38b4c8260c72889fa9b750c5/src/result-async.ts#L168)

##### Type Parameters

• **T** *extends* readonly \[[`ResultAsync`](../wiki/Class.ResultAsync)\<`unknown`, `unknown`\>, [`ResultAsync`](../wiki/Class.ResultAsync)\<`unknown`, `unknown`\>\]

##### Parameters

###### asyncResultList

`T`

##### Returns

`CombineResultAsyncs`\<`T`\>

#### Call Signature

> `static` **combine**\<`T`\>(`asyncResultList`): `CombineResultAsyncs`\<`T`\>

Defined in: [result-async.ts:171](https://github.com/inaiat/resultar/blob/1e675570c6475b4c38b4c8260c72889fa9b750c5/src/result-async.ts#L171)

##### Type Parameters

• **T** *extends* readonly [`ResultAsync`](../wiki/Class.ResultAsync)\<`unknown`, `unknown`\>[]

##### Parameters

###### asyncResultList

`T`

##### Returns

`CombineResultAsyncs`\<`T`\>

***

### combineWithAllErrors()

#### Call Signature

> `static` **combineWithAllErrors**\<`T`\>(`asyncResultList`): `CombineResultsWithAllErrorsArrayAsync`\<`T`\>

Defined in: [result-async.ts:180](https://github.com/inaiat/resultar/blob/1e675570c6475b4c38b4c8260c72889fa9b750c5/src/result-async.ts#L180)

##### Type Parameters

• **T** *extends* readonly \[[`ResultAsync`](../wiki/Class.ResultAsync)\<`unknown`, `unknown`\>, [`ResultAsync`](../wiki/Class.ResultAsync)\<`unknown`, `unknown`\>\]

##### Parameters

###### asyncResultList

`T`

##### Returns

`CombineResultsWithAllErrorsArrayAsync`\<`T`\>

#### Call Signature

> `static` **combineWithAllErrors**\<`T`\>(`asyncResultList`): `CombineResultsWithAllErrorsArrayAsync`\<`T`\>

Defined in: [result-async.ts:183](https://github.com/inaiat/resultar/blob/1e675570c6475b4c38b4c8260c72889fa9b750c5/src/result-async.ts#L183)

##### Type Parameters

• **T** *extends* readonly [`ResultAsync`](../wiki/Class.ResultAsync)\<`unknown`, `unknown`\>[]

##### Parameters

###### asyncResultList

`T`

##### Returns

`CombineResultsWithAllErrorsArrayAsync`\<`T`\>

***

### errAsync()

#### Call Signature

> `static` **errAsync**\<`T`, `E`\>(`err`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

Defined in: [result-async.ts:96](https://github.com/inaiat/resultar/blob/1e675570c6475b4c38b4c8260c72889fa9b750c5/src/result-async.ts#L96)

Returns a ResultAsync instance that is immediately resolved with a Result.err(error).

##### Type Parameters

• **T** = `never`

• **E** = `unknown`

##### Parameters

###### err

`E`

##### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

A ResultAsync instance with the given error and value type T.

#### Call Signature

> `static` **errAsync**\<`T`, `E`\>(`err`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `void`\>

Defined in: [result-async.ts:98](https://github.com/inaiat/resultar/blob/1e675570c6475b4c38b4c8260c72889fa9b750c5/src/result-async.ts#L98)

Returns a ResultAsync instance that is immediately resolved with a Result.err(error).

##### Type Parameters

• **T** = `never`

• **E** *extends* `void` = `void`

##### Parameters

###### err

`void`

##### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `void`\>

A ResultAsync instance with the given error and value type T.

***

### fromPromise()

> `static` **fromPromise**\<`T`, `E`\>(`promise`, `errorFn`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

Defined in: [result-async.ts:159](https://github.com/inaiat/resultar/blob/1e675570c6475b4c38b4c8260c72889fa9b750c5/src/result-async.ts#L159)

Returns a ResultAsync instance that is resolved with a Result.ok(value) or Result.err(error)
based on the provided promise.

#### Type Parameters

• **T**

• **E**

#### Parameters

##### promise

`PromiseLike`\<`T`\>

The promise to be wrapped in a ResultAsync.

##### errorFn

(`e`) => `E`

A function that transforms the error from the promise into the error type E.

#### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

A ResultAsync instance with the given promise and error type E.

***

### fromSafePromise()

> `static` **fromSafePromise**\<`T`, `E`\>(`promise`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

Defined in: [result-async.ts:143](https://github.com/inaiat/resultar/blob/1e675570c6475b4c38b4c8260c72889fa9b750c5/src/result-async.ts#L143)

Returns a ResultAsync instance that is resolved with a Result.ok(value) or Result.err(error)
based on the provided promise.

#### Type Parameters

• **T**

• **E** = `never`

#### Parameters

##### promise

`PromiseLike`\<`T`\>

The promise to be wrapped in a ResultAsync.

#### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

A ResultAsync instance with the given promise and error type E.

***

### fromThrowable()

> `static` **fromThrowable**\<`A`, `T`, `E`\>(`fn`, `errorFn`?): (...`args`) => [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

Defined in: [result-async.ts:203](https://github.com/inaiat/resultar/blob/1e675570c6475b4c38b4c8260c72889fa9b750c5/src/result-async.ts#L203)

Wraps a async function with a try catch, creating a new function with the same
arguments but returning `Ok` if successful, `Err` if the function throws

#### Type Parameters

• **A** *extends* readonly `any`[]

• **T**

• **E**

#### Parameters

##### fn

(...`args`) => `Promise`\<`T`\>

function to wrap with ok on success or err on failure

##### errorFn?

(`err`) => `E`

when an error is thrown, this will wrap the error result if provided

#### Returns

`Function`

a new function that returns a `ResultAsync`

##### Parameters

###### args

...`A`

##### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

***

### okAsync()

#### Call Signature

> `static` **okAsync**\<`T`, `E`\>(`value`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

Defined in: [result-async.ts:74](https://github.com/inaiat/resultar/blob/1e675570c6475b4c38b4c8260c72889fa9b750c5/src/result-async.ts#L74)

Returns a ResultAsync instance that is immediately resolved with a Result.ok(value).

##### Type Parameters

• **T**

• **E** = `never`

##### Parameters

###### value

`T`

The value to be wrapped in a Result.ok.

##### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

A ResultAsync instance with the given value and error type E.

#### Call Signature

> `static` **okAsync**\<`T`, `E`\>(`value`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`void`, `E`\>

Defined in: [result-async.ts:76](https://github.com/inaiat/resultar/blob/1e675570c6475b4c38b4c8260c72889fa9b750c5/src/result-async.ts#L76)

Returns a ResultAsync instance that is immediately resolved with a Result.ok(value).

##### Type Parameters

• **T** *extends* `void` = `void`

• **E** = `never`

##### Parameters

###### value

`void`

The value to be wrapped in a Result.ok.

##### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`void`, `E`\>

A ResultAsync instance with the given value and error type E.

***

### tryCatch()

> `static` **tryCatch**\<`T`, `E`\>(`fn`, `errorFn`?): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

Defined in: [result-async.ts:124](https://github.com/inaiat/resultar/blob/1e675570c6475b4c38b4c8260c72889fa9b750c5/src/result-async.ts#L124)

Creates a ResultAsync from a Promise, catching any errors that occur during its execution.

#### Type Parameters

• **T**

• **E**

#### Parameters

##### fn

`Promise`\<`T`\>

The Promise to be wrapped in a ResultAsync.

##### errorFn?

(`e`) => `E`

Optional function to transform the caught error into a specific error type.
                 If not provided, the original error will be used.

#### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

A ResultAsync that will resolve to Ok with the promise's value if successful,
         or Err with either the transformed error (if errorFn is provided) or the original error.

#### Example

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

> `static` **unitAsync**\<`E`\>(): [`ResultAsync`](../wiki/Class.ResultAsync)\<`undefined`, `E`\>

Defined in: [result-async.ts:86](https://github.com/inaiat/resultar/blob/1e675570c6475b4c38b4c8260c72889fa9b750c5/src/result-async.ts#L86)

Returns a ResultAsync that is immediately resolved with a Result.ok(undefined) value.

#### Type Parameters

• **E** = `never`

#### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`undefined`, `E`\>

A ResultAsync instance with undefined as the value type and E as the error type.

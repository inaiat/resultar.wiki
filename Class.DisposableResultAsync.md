[resultar](../wiki/Home) / DisposableResultAsync

# Class: DisposableResultAsync\<T, E\>

Defined in: [result-async.ts:69](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result-async.ts#L69)

## Type Parameters

### T

`T`

### E

`E`

## Implements

- `PromiseLike`\<[`Result`](../wiki/TypeAlias.Result)\<`T`, `E`\>\>
- `AsyncDisposable`

## Constructors

### Constructor

> **new DisposableResultAsync**\<`T`, `E`\>(`res`, `finalizer`): `DisposableResultAsync`\<`T`, `E`\>

Defined in: [result-async.ts:74](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result-async.ts#L74)

#### Parameters

##### res

`Promise`\<[`Result`](../wiki/TypeAlias.Result)\<`T`, `E`\>\>

##### finalizer

`ResultAsyncFinalizer`\<`T`, `E`\>

#### Returns

`DisposableResultAsync`\<`T`, `E`\>

## Methods

### \[asyncDispose\]()

> **\[asyncDispose\]**(): `Promise`\<`void`\>

Defined in: [result-async.ts:86](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result-async.ts#L86)

#### Returns

`Promise`\<`void`\>

#### Implementation of

`AsyncDisposable.[asyncDispose]`

***

### then()

> **then**\<`A`, `B`\>(`successCallback?`, `failureCallback?`): `PromiseLike`\<`A` \| `B`\>

Defined in: [result-async.ts:79](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result-async.ts#L79)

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

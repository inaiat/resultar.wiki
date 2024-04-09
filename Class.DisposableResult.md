[resultar](../wiki/Home) / DisposableResult

# Class: DisposableResult\<T, E\>

A `Disposable` is an object that has a `dispose` method that can be used to
clean up resources.

## Type parameters

• **T**

• **E**

## Implements

- `Resultable`\<`T`, `E`\>
- `Disposable`

## Constructors

### new DisposableResult(result, finalizer)

> **new DisposableResult**\<`T`, `E`\>(`result`, `finalizer`): [`DisposableResult`](../wiki/Class.DisposableResult)\<`T`, `E`\>

#### Parameters

• **result**: `Resultable`\<`T`, `E`\>

• **finalizer**

#### Returns

[`DisposableResult`](../wiki/Class.DisposableResult)\<`T`, `E`\>

#### Source

[result.ts:395](https://github.com/inaiat/resultar/blob/c2279236936f1c27556aa707d729f7cf991781b4/src/result.ts#L395)

## Properties

### finalizer()

> **`private`** **`readonly`** **finalizer**: (`value`, `error`) => `void`

#### Parameters

• **value**: `T`

• **error**: `E`

#### Returns

`void`

#### Source

[result.ts:396](https://github.com/inaiat/resultar/blob/c2279236936f1c27556aa707d729f7cf991781b4/src/result.ts#L396)

***

### result

> **`readonly`** **result**: `Resultable`\<`T`, `E`\>

#### Source

[result.ts:395](https://github.com/inaiat/resultar/blob/c2279236936f1c27556aa707d729f7cf991781b4/src/result.ts#L395)

## Accessors

### error

> **`get`** **error**(): `E`

#### Returns

`E`

#### Source

[result.ts:402](https://github.com/inaiat/resultar/blob/c2279236936f1c27556aa707d729f7cf991781b4/src/result.ts#L402)

***

### value

> **`get`** **value**(): `T`

#### Returns

`T`

#### Source

[result.ts:398](https://github.com/inaiat/resultar/blob/c2279236936f1c27556aa707d729f7cf991781b4/src/result.ts#L398)

## Methods

### `[dispose]`()

> **[dispose]**(): `void`

#### Returns

`void`

#### Implementation of

`Disposable.[dispose]`

#### Source

[result.ts:426](https://github.com/inaiat/resultar/blob/c2279236936f1c27556aa707d729f7cf991781b4/src/result.ts#L426)

***

### \_unsafeUnwrap()

> **\_unsafeUnwrap**(`config`?): `T`

#### Parameters

• **config?**: `ErrorConfig`

#### Returns

`T`

#### Implementation of

`Resultable._unsafeUnwrap`

#### Source

[result.ts:406](https://github.com/inaiat/resultar/blob/c2279236936f1c27556aa707d729f7cf991781b4/src/result.ts#L406)

***

### \_unsafeUnwrapErr()

> **\_unsafeUnwrapErr**(`config`?): `E`

#### Parameters

• **config?**: `ErrorConfig`

#### Returns

`E`

#### Implementation of

`Resultable._unsafeUnwrapErr`

#### Source

[result.ts:410](https://github.com/inaiat/resultar/blob/c2279236936f1c27556aa707d729f7cf991781b4/src/result.ts#L410)

***

### isErr()

> **isErr**(): `boolean`

#### Returns

`boolean`

#### Implementation of

`Resultable.isErr`

#### Source

[result.ts:418](https://github.com/inaiat/resultar/blob/c2279236936f1c27556aa707d729f7cf991781b4/src/result.ts#L418)

***

### isOk()

> **isOk**(): `boolean`

#### Returns

`boolean`

#### Implementation of

`Resultable.isOk`

#### Source

[result.ts:414](https://github.com/inaiat/resultar/blob/c2279236936f1c27556aa707d729f7cf991781b4/src/result.ts#L414)

***

### unwrapOr()

> **unwrapOr**\<`A`\>(`defaultValue`): `T` \| `A`

#### Type parameters

• **A**

#### Parameters

• **defaultValue**: `A`

#### Returns

`T` \| `A`

#### Implementation of

`Resultable.unwrapOr`

#### Source

[result.ts:422](https://github.com/inaiat/resultar/blob/c2279236936f1c27556aa707d729f7cf991781b4/src/result.ts#L422)

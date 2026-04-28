[resultar](../wiki/Home) / DisposableResult

# Class: DisposableResult\<T, E\>

Defined in: [result.ts:751](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L751)

A `Disposable` is an object that has a `dispose` method that can be used to
clean up resources.

## Type Parameters

### T

`T`

### E

`E`

## Implements

- `Resultable`\<`T`, `E`\>
- `Disposable`

## Constructors

### Constructor

> **new DisposableResult**\<`T`, `E`\>(`result`, `finalizer`): `DisposableResult`\<`T`, `E`\>

Defined in: [result.ts:756](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L756)

#### Parameters

##### result

[`Result`](../wiki/TypeAlias.Result)\<`T`, `E`\>

##### finalizer

`ResultFinalizer`\<`T`, `E`\>

#### Returns

`DisposableResult`\<`T`, `E`\>

## Properties

### result

> `readonly` **result**: [`Result`](../wiki/TypeAlias.Result)\<`T`, `E`\>

Defined in: [result.ts:754](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L754)

## Accessors

### error

#### Get Signature

> **get** **error**(): `E`

Defined in: [result.ts:765](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L765)

##### Returns

`E`

#### Implementation of

`Resultable.error`

***

### value

#### Get Signature

> **get** **value**(): `T`

Defined in: [result.ts:761](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L761)

##### Returns

`T`

#### Implementation of

`Resultable.value`

## Methods

### \_unsafeUnwrap()

> **\_unsafeUnwrap**(`config?`): `T`

Defined in: [result.ts:769](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L769)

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

> **\_unsafeUnwrapErr**(`config?`): `E`

Defined in: [result.ts:773](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L773)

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

### \[dispose\]()

> **\[dispose\]**(): `void`

Defined in: [result.ts:789](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L789)

#### Returns

`void`

#### Implementation of

`Disposable.[dispose]`

***

### isErr()

> **isErr**(): `boolean`

Defined in: [result.ts:781](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L781)

Used to check if a `Result` is an `Err`

#### Returns

`boolean`

`true` if the result is an `Err` variant of Result

#### Implementation of

`Resultable.isErr`

***

### isOk()

> **isOk**(): `boolean`

Defined in: [result.ts:777](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L777)

Used to check if a `Result` is an `OK`

#### Returns

`boolean`

`true` if the result is an `OK` variant of Result

#### Implementation of

`Resultable.isOk`

***

### unwrapOr()

> **unwrapOr**\<`A`\>(`defaultValue`): `T` \| `A`

Defined in: [result.ts:785](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L785)

Unwrap the `Ok` value, or return the default if there is an `Err`

#### Type Parameters

##### A

`A`

#### Parameters

##### defaultValue

`A`

#### Returns

`T` \| `A`

#### Implementation of

`Resultable.unwrapOr`

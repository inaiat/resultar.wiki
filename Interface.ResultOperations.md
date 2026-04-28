[resultar](../wiki/Home) / ResultOperations

# Interface: ResultOperations\<T, E\>

Defined in: [result.ts:105](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L105)

## Extended by

- [`ErrResult`](../wiki/Interface.ErrResult)
- [`OkResult`](../wiki/Interface.OkResult)

## Type Parameters

### T

`T`

### E

`E`

## Methods

### \_unsafeUnwrap()

> **\_unsafeUnwrap**(`config?`): `T`

Defined in: [result.ts:109](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L109)

#### Parameters

##### config?

`ErrorConfig`

#### Returns

`T`

***

### \_unsafeUnwrapErr()

> **\_unsafeUnwrapErr**(`config?`): `E`

Defined in: [result.ts:110](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L110)

#### Parameters

##### config?

`ErrorConfig`

#### Returns

`E`

***

### \[iterator\]()

> **\[iterator\]**(): `Generator`\<[`Result`](../wiki/TypeAlias.Result)\<`never`, `E`\>, `T`\>

Defined in: [result.ts:157](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L157)

#### Returns

`Generator`\<[`Result`](../wiki/TypeAlias.Result)\<`never`, `E`\>, `T`\>

***

### andThen()

> **andThen**\<`X`, `Y`\>(`f`): [`Result`](../wiki/TypeAlias.Result)\<`X`, `E` \| `Y`\>

Defined in: [result.ts:118](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L118)

#### Type Parameters

##### X

`X`

##### Y

`Y`

#### Parameters

##### f

(`t`) => [`Result`](../wiki/TypeAlias.Result)\<`X`, `Y`\>

#### Returns

[`Result`](../wiki/TypeAlias.Result)\<`X`, `E` \| `Y`\>

***

### asyncAndThen()

> **asyncAndThen**\<`X`, `Y`\>(`f`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`X`, `E` \| `Y`\>

Defined in: [result.ts:137](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L137)

#### Type Parameters

##### X

`X`

##### Y

`Y`

#### Parameters

##### f

(`t`) => [`ResultAsync`](../wiki/Class.ResultAsync)\<`X`, `Y`\>

#### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`X`, `E` \| `Y`\>

***

### asyncMap()

> **asyncMap**\<`X`\>(`f`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`X`, `E`\>

Defined in: [result.ts:138](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L138)

#### Type Parameters

##### X

`X`

#### Parameters

##### f

(`t`) => `Promise`\<`X`\>

#### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`X`, `E`\>

***

### catchTag()

> **catchTag**\<`Tag`, `R`\>(`tag`, `f`): [`Result`](../wiki/TypeAlias.Result)\<`T` \| `InferOkTypes`\<`R`\>, `Exclude`\<`E`, \{ `_tag`: `Tag`; \}\> \| `InferErrTypes`\<`R`\>\>

Defined in: [result.ts:127](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L127)

#### Type Parameters

##### Tag

`Tag` *extends* `string`

##### R

`R` *extends* [`Result`](../wiki/TypeAlias.Result)\<`unknown`, `unknown`\>

#### Parameters

##### tag

`Tag`

##### f

(`error`) => `R`

#### Returns

[`Result`](../wiki/TypeAlias.Result)\<`T` \| `InferOkTypes`\<`R`\>, `Exclude`\<`E`, \{ `_tag`: `Tag`; \}\> \| `InferErrTypes`\<`R`\>\>

***

### catchTags()

> **catchTags**\<`Handlers`\>(`handlers`): [`Result`](../wiki/TypeAlias.Result)\<`T` \| `InferOkTypes`\<`CatchTagHandlerResult`\<`Handlers`\>\>, `Exclude`\<`E`, \{ `_tag`: keyof `Handlers` & `string`; \}\> \| `InferErrTypes`\<`CatchTagHandlerResult`\<`Handlers`\>\>\>

Defined in: [result.ts:131](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L131)

#### Type Parameters

##### Handlers

`Handlers` *extends* `object`

#### Parameters

##### handlers

`Handlers` & `CatchTagHandlers`\<`E`, `Handlers`\>

#### Returns

[`Result`](../wiki/TypeAlias.Result)\<`T` \| `InferOkTypes`\<`CatchTagHandlerResult`\<`Handlers`\>\>, `Exclude`\<`E`, \{ `_tag`: keyof `Handlers` & `string`; \}\> \| `InferErrTypes`\<`CatchTagHandlerResult`\<`Handlers`\>\>\>

***

### filterOrElse()

#### Call Signature

> **filterOrElse**\<`U`, `F`\>(`predicate`, `onFalse`): [`Result`](../wiki/TypeAlias.Result)\<`U`, `E` \| `F`\>

Defined in: [result.ts:112](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L112)

##### Type Parameters

###### U

`U`

###### F

`F`

##### Parameters

###### predicate

(`value`) => `value is U`

###### onFalse

(`value`) => `F`

##### Returns

[`Result`](../wiki/TypeAlias.Result)\<`U`, `E` \| `F`\>

#### Call Signature

> **filterOrElse**\<`F`\>(`predicate`, `onFalse`): [`Result`](../wiki/TypeAlias.Result)\<`T`, `E` \| `F`\>

Defined in: [result.ts:116](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L116)

##### Type Parameters

###### F

`F`

##### Parameters

###### predicate

(`value`) => `boolean`

###### onFalse

(`value`) => `F`

##### Returns

[`Result`](../wiki/TypeAlias.Result)\<`T`, `E` \| `F`\>

***

### if()

> **if**(`fCondition`): `object`

Defined in: [result.ts:119](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L119)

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

(`t`) => [`Result`](../wiki/TypeAlias.Result)\<`X1`, `Y1`\>

###### Returns

`object`

###### false

> **false**: \<`X2`, `Y2`\>(`fFalse`) => [`Result`](../wiki/TypeAlias.Result)\<`X1` \| `X2`, `E` \| `Y1` \| `Y2`\>

###### Type Parameters

###### X2

`X2`

###### Y2

`Y2`

###### Parameters

###### fFalse

(`t`) => [`Result`](../wiki/TypeAlias.Result)\<`X2`, `Y2`\>

###### Returns

[`Result`](../wiki/TypeAlias.Result)\<`X1` \| `X2`, `E` \| `Y1` \| `Y2`\>

***

### isErr()

> **isErr**(): `this is ErrResult<T, E>`

Defined in: [result.ts:107](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L107)

#### Returns

`this is ErrResult<T, E>`

***

### isOk()

> **isOk**(): `this is OkResult<T, E>`

Defined in: [result.ts:106](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L106)

#### Returns

`this is OkResult<T, E>`

***

### log()

> **log**(`fn`): `this`

Defined in: [result.ts:152](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L152)

#### Parameters

##### fn

(`t?`, `e?`) => `void`

#### Returns

`this`

***

### map()

> **map**\<`X`\>(`f`): [`Result`](../wiki/TypeAlias.Result)\<`X`, `E`\>

Defined in: [result.ts:111](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L111)

#### Type Parameters

##### X

`X`

#### Parameters

##### f

(`t`) => `X`

#### Returns

[`Result`](../wiki/TypeAlias.Result)\<`X`, `E`\>

***

### mapErr()

> **mapErr**\<`X`\>(`fn`): [`Result`](../wiki/TypeAlias.Result)\<`T`, `X`\>

Defined in: [result.ts:117](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L117)

#### Type Parameters

##### X

`X`

#### Parameters

##### fn

(`t`) => `X`

#### Returns

[`Result`](../wiki/TypeAlias.Result)\<`T`, `X`\>

***

### match()

> **match**\<`A`, `B`\>(`fnOk`, `fnErr`): `A` \| `B`

Defined in: [result.ts:139](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L139)

#### Type Parameters

##### A

`A`

##### B

`B` = `A`

#### Parameters

##### fnOk

(`t`) => `A`

##### fnErr

(`e`) => `B`

#### Returns

`A` \| `B`

***

### matchTags()

> **matchTags**\<`A`, `Handlers`\>(`fnOk`, `handlers`): `A` \| `MatchTagHandlerResult`\<`Handlers`\>

Defined in: [result.ts:140](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L140)

#### Type Parameters

##### A

`A`

##### Handlers

`Handlers` *extends* `object`

#### Parameters

##### fnOk

(`t`) => `A`

##### handlers

`Handlers` & `{ readonly [Tag in string]: (error: Extract<E, { _tag: Tag }>) => unknown }` & \[`Exclude`\<`Extract`\<`E`, `Error`\>, `TaggedErrorValue`\>\] *extends* \[`never`\] ? `object` : `object` & \{ readonly \[Tag in string \| number \| symbol\]: Tag extends ErrorTagsOf\<E\> \| "Error" ? Handlers\[Tag\] : never \}

#### Returns

`A` \| `MatchTagHandlerResult`\<`Handlers`\>

***

### matchTagsPartial()

> **matchTagsPartial**\<`A`, `B`, `Handlers`\>(`fnOk`, `handlers`, `fallback`): `A` \| `B` \| `MatchTagHandlerResult`\<`Handlers`\>

Defined in: [result.ts:144](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L144)

#### Type Parameters

##### A

`A`

##### B

`B`

##### Handlers

`Handlers` *extends* `object`

#### Parameters

##### fnOk

(`t`) => `A`

##### handlers

`Handlers` & `PartialMatchTagHandlers`\<`E`, `Handlers`\>

##### fallback

(`error`) => `B`

#### Returns

`A` \| `B` \| `MatchTagHandlerResult`\<`Handlers`\>

***

### orElse()

> **orElse**\<`R`\>(`f`): [`Result`](../wiki/TypeAlias.Result)\<`T` \| `InferOkTypes`\<`R`\>, `InferErrTypes`\<`R`\>\>

Defined in: [result.ts:124](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L124)

#### Type Parameters

##### R

`R` *extends* [`Result`](../wiki/TypeAlias.Result)\<`unknown`, `unknown`\>

#### Parameters

##### f

(`e`) => `R`

#### Returns

[`Result`](../wiki/TypeAlias.Result)\<`T` \| `InferOkTypes`\<`R`\>, `InferErrTypes`\<`R`\>\>

***

### pipe()

#### Call Signature

> **pipe**\<`A`\>(`ab`): `A`

Defined in: [result.ts:149](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L149)

##### Type Parameters

###### A

`A`

##### Parameters

###### ab

`PipeFn`\<[`Result`](../wiki/TypeAlias.Result)\<`T`, `E`\>, `A`\>

##### Returns

`A`

#### Call Signature

> **pipe**\<`A`, `B`\>(`ab`, `bc`): `B`

Defined in: [result.ts:150](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L150)

##### Type Parameters

###### A

`A`

###### B

`B`

##### Parameters

###### ab

`PipeFn`\<[`Result`](../wiki/TypeAlias.Result)\<`T`, `E`\>, `A`\>

###### bc

`PipeFn`\<`A`, `B`\>

##### Returns

`B`

#### Call Signature

> **pipe**\<`A`, `B`, `C`\>(`ab`, `bc`, `cd`): `C`

Defined in: [result.ts:151](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L151)

##### Type Parameters

###### A

`A`

###### B

`B`

###### C

`C`

##### Parameters

###### ab

`PipeFn`\<[`Result`](../wiki/TypeAlias.Result)\<`T`, `E`\>, `A`\>

###### bc

`PipeFn`\<`A`, `B`\>

###### cd

`PipeFn`\<`B`, `C`\>

##### Returns

`C`

***

### safeUnwrap()

> **safeUnwrap**(): `Generator`\<[`Result`](../wiki/TypeAlias.Result)\<`never`, `E`\>, `T`\>

Defined in: [result.ts:158](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L158)

#### Returns

`Generator`\<[`Result`](../wiki/TypeAlias.Result)\<`never`, `E`\>, `T`\>

***

### tap()

> **tap**(`fn`): `this`

Defined in: [result.ts:153](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L153)

#### Parameters

##### fn

(`t`) => `void`

#### Returns

`this`

***

### tapError()

> **tapError**(`fn`): `this`

Defined in: [result.ts:154](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L154)

#### Parameters

##### fn

(`e`) => `void`

#### Returns

`this`

***

### toDisposable()

> **toDisposable**(`f`): [`DisposableResult`](../wiki/Class.DisposableResult)\<`T`, `E`\>

Defined in: [result.ts:155](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L155)

#### Parameters

##### f

`ResultFinalizer`\<`T`, `E`\>

#### Returns

[`DisposableResult`](../wiki/Class.DisposableResult)\<`T`, `E`\>

***

### unwrapOr()

> **unwrapOr**\<`A`\>(`defaultValue`): `T` \| `A`

Defined in: [result.ts:108](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L108)

#### Type Parameters

##### A

`A`

#### Parameters

##### defaultValue

`A`

#### Returns

`T` \| `A`

***

### unwrapOrThrow()

> **unwrapOrThrow**(): `T`

Defined in: [result.ts:156](https://github.com/inaiat/resultar/blob/0a8866a43c2343a361127302b50fb385187195cc/src/result.ts#L156)

#### Returns

`T`

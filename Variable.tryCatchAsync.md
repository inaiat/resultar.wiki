[resultar](../wiki/Home) / tryCatchAsync

# Variable: tryCatchAsync

> `const` **tryCatchAsync**: \{\<`T`\>(`fn`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `unknown`\>; \<`T`, `E`\>(`fn`, `errorFn`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>; \} = `ResultAsync.tryCatch`

Defined in: [result-async.ts:739](https://github.com/inaiat/resultar/blob/7e7e85d030aa9516e9cb5373ae8d3e4ec3fccc4b/src/result-async.ts#L739)

## Call Signature

> \<`T`\>(`fn`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `unknown`\>

Creates a ResultAsync from a Promise, catching any errors that occur during its execution.

### Type Parameters

#### T

`T`

### Parameters

#### fn

`Promise`\<`T`\> \| (() => `Promise`\<`T`\>)

The Promise or a function returning a Promise to be wrapped in a ResultAsync.

### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `unknown`\>

A ResultAsync that will resolve to Ok with the promise's value if successful,
         or Err with either the transformed error (if errorFn is provided) or the original error.

### Example

```typescript
// Without error transformer
const result = ResultAsync.tryCatch(Promise.resolve(42));

// With error transformer
const result = ResultAsync.tryCatch(
  fetch('https://api.example.com'),
  (error) => new CustomError('API request failed')
);
```

## Call Signature

> \<`T`, `E`\>(`fn`, `errorFn`): [`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

Creates a ResultAsync from a Promise, catching any errors that occur during its execution.

### Type Parameters

#### T

`T`

#### E

`E`

### Parameters

#### fn

`Promise`\<`T`\> \| (() => `Promise`\<`T`\>)

The Promise or a function returning a Promise to be wrapped in a ResultAsync.

#### errorFn

(`e`) => `E`

Optional function to transform the caught error into a specific error type.
                 If not provided, the original error will be used.

### Returns

[`ResultAsync`](../wiki/Class.ResultAsync)\<`T`, `E`\>

A ResultAsync that will resolve to Ok with the promise's value if successful,
         or Err with either the transformed error (if errorFn is provided) or the original error.

### Example

```typescript
// Without error transformer
const result = ResultAsync.tryCatch(Promise.resolve(42));

// With error transformer
const result = ResultAsync.tryCatch(
  fetch('https://api.example.com'),
  (error) => new CustomError('API request failed')
);
```

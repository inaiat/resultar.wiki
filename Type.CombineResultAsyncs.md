[resultar](../wiki/Home) / CombineResultAsyncs

# Type alias: CombineResultAsyncs\<T\>

> **CombineResultAsyncs**\<`T`\>: `IsLiteralArray`\<`T`\> extends `1` ? `TraverseAsync`\<`UnwrapAsync`\<`T`\>\> : [`ResultAsync`](../wiki/Class.ResultAsync)\<`ExtractOkAsyncTypes`\<`T`\>, `ExtractErrAsyncTypes`\<`T`\>\[`number`\]\>

## Type parameters

• **T** extends `ReadonlyArray`\<[`ResultAsync`](../wiki/Class.ResultAsync)\<`unknown`, `unknown`\>\>

## Source

[result-async.ts:21](https://github.com/inaiat/resultar/blob/3eebd1d3875783ff1f972f8bfac9d810a18d479e/src/result-async.ts#L21)

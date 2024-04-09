[resultar](../wiki/Home) / CombineResultAsyncs

# Type alias: CombineResultAsyncs\<T\>

> **CombineResultAsyncs**\<`T`\>: `IsLiteralArray`\<`T`\> extends `1` ? `TraverseAsync`\<`UnwrapAsync`\<`T`\>\> : [`ResultAsync`](../wiki/Class.ResultAsync)\<`ExtractOkAsyncTypes`\<`T`\>, `ExtractErrAsyncTypes`\<`T`\>\[`number`\]\>

## Type parameters

• **T** extends `ReadonlyArray`\<[`ResultAsync`](../wiki/Class.ResultAsync)\<`unknown`, `unknown`\>\>

## Source

[result-async.ts:21](https://github.com/inaiat/resultar/blob/c2279236936f1c27556aa707d729f7cf991781b4/src/result-async.ts#L21)

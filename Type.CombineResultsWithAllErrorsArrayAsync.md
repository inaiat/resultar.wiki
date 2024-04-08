[resultar](../wiki/Home) / CombineResultsWithAllErrorsArrayAsync

# Type alias: CombineResultsWithAllErrorsArrayAsync\<T\>

> **CombineResultsWithAllErrorsArrayAsync**\<`T`\>: `IsLiteralArray`\<`T`\> extends `1` ? `TraverseWithAllErrorsAsync`\<`UnwrapAsync`\<`T`\>\> : [`ResultAsync`](../wiki/Class.ResultAsync)\<`ExtractOkAsyncTypes`\<`T`\>, `ExtractErrAsyncTypes`\<`T`\>\[`number`\][]\>

## Type parameters

• **T** extends `ReadonlyArray`\<[`ResultAsync`](../wiki/Class.ResultAsync)\<`unknown`, `unknown`\>\>

## Source

[result-async.ts:213](https://github.com/inaiat/resultar/blob/9fe5c14dd11608079bbd131479263cb8a1dea64b/src/result-async.ts#L213)

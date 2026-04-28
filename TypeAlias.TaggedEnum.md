[resultar](../wiki/Home) / TaggedEnum

# Type Alias: TaggedEnum\<Members\>

> **TaggedEnum**\<`Members`\> = `{ readonly [Tag in keyof Members]: Readonly<Members[Tag]> & { _tag: Tag } }`\[keyof `Members`\]

Defined in: [tagged-error.ts:160](https://github.com/inaiat/resultar/blob/b80764e9bc5bbe9f9a63a0462dadf4d923759ed9/src/tagged-error.ts#L160)

## Type Parameters

### Members

`Members` *extends* `Record`\<`string`, `Record`\<`PropertyKey`, `unknown`\>\>

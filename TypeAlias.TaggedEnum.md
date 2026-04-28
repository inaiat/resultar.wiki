[resultar](../wiki/Home) / TaggedEnum

# Type Alias: TaggedEnum\<Members\>

> **TaggedEnum**\<`Members`\> = `{ readonly [Tag in keyof Members]: Readonly<Members[Tag]> & { _tag: Tag } }`\[keyof `Members`\]

Defined in: [tagged-error.ts:160](https://github.com/inaiat/resultar/blob/fbd7c700ba43339fdbb3d5fda6d9ddec0a4a54aa/src/tagged-error.ts#L160)

## Type Parameters

### Members

`Members` *extends* `Record`\<`string`, `Record`\<`PropertyKey`, `unknown`\>\>

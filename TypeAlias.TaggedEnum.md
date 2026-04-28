[resultar](../wiki/Home) / TaggedEnum

# Type Alias: TaggedEnum\<Members\>

> **TaggedEnum**\<`Members`\> = `{ readonly [Tag in keyof Members]: Readonly<Members[Tag]> & { _tag: Tag } }`\[keyof `Members`\]

Defined in: [tagged-error.ts:160](https://github.com/inaiat/resultar/blob/18979f2855a07a0c2f61e77945835498d9f2a247/src/tagged-error.ts#L160)

## Type Parameters

### Members

`Members` *extends* `Record`\<`string`, `Record`\<`PropertyKey`, `unknown`\>\>

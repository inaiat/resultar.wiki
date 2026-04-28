[resultar](../wiki/Home) / TaggedEnum

# Type Alias: TaggedEnum\<Members\>

> **TaggedEnum**\<`Members`\> = `{ readonly [Tag in keyof Members]: Readonly<Members[Tag]> & { _tag: Tag } }`\[keyof `Members`\]

Defined in: [tagged-error.ts:160](https://github.com/inaiat/resultar/blob/7deb856e1391085a1b6f4fbec2f9f7874a7b48c1/src/tagged-error.ts#L160)

## Type Parameters

### Members

`Members` *extends* `Record`\<`string`, `Record`\<`PropertyKey`, `unknown`\>\>

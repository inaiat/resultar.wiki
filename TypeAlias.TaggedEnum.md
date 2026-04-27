[resultar](../wiki/Home) / TaggedEnum

# Type Alias: TaggedEnum\<Members\>

> **TaggedEnum**\<`Members`\> = `{ readonly [Tag in keyof Members]: Readonly<Members[Tag]> & { _tag: Tag } }`\[keyof `Members`\]

Defined in: [tagged-error.ts:160](https://github.com/inaiat/resultar/blob/e0d22be45788e11516c17bd49da8f49033aa17f7/src/tagged-error.ts#L160)

## Type Parameters

### Members

`Members` *extends* `Record`\<`string`, `Record`\<`PropertyKey`, `unknown`\>\>

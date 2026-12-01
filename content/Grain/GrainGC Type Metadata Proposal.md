---
publish: "true"
---
> This was a pre-prosoal for adding 

With 0.7 it would be nice if we could drop the compilers use of linear memory by default entirely, currently everything is ported so the only place where we are using linear memory still is in wasi calls, and type metadata. We can't do anything about the wasi calls however we can do something about the `metadata` my proposal is to change the design of of our metadata as follows: 
```
// getMetaData(type_hash: WasmI32): TypeMetaDataEntry
// MetaData: RecordMetaData | AdtMetaData
// RecordMetaData: [ true, ...fields: Array<String> ]
// AdtMetaData: [ false, variants: Array<VariantMetaData> ]
// VariantMetaData: [ name: String ] ; We disambiguate based on arr side
// VariantMetaData: [ name: String, record: RecordMetaData ] ; We disambiguate based on arr side
```

This works well with grain's current layout in fact strings can just be regular grain strings and the objects can be regular grain objects though they won't exist in the type system so you'll need to operate on them directly. The idea would be instead of compiling a hashtable in linear memory we directly compile a switch statement that returns the correct gc object based on the input, with the future goal of replacing all the instances of `TypeHashes` in the ast with a `TypeIndex` computed at compile time after we link object files, this way we could move directly to a br table. 

The main benefit of this is we drop the real need for the compiler to use linear memory beyond wasi.
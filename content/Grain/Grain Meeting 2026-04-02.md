---
publish: "true"
---

### Binaryen
Binaryen v127 merged a pr that broke our build process for libbinaryen, I got things working again. Because the binaryen releases happend so fast for `v127`, `v128`, `v129` we are going to need to use patches I have prs up for `v127` and `v128` [here #155](https://github.com/grain-lang/libbinaryen/pull/155) and [here #256](https://github.com/grain-lang/libbinaryen/pull/156) with matching corresponding prs up on `binaryen.ml`, I'll get a pr up on binaryen.ml for v129 soon I just need to move some stuff around because `DataSegment` was split into a reference type. 

I also got a pr merged into binaryen [here](https://github.com/WebAssembly/binaryen/pull/8565) which means we can drop the patch in `v130`.

We do need to update our jsoo now for a js parsing bug fix. 
#### Memory.compare
I put up a pr here [#2376](https://github.com/grain-lang/grain/pull/2376) that moves `Memory.compare` out of the compiler and into the runtime. The motivation for this is we handle all the wasm gc compares in the runtime, and this removes a pretty large chunk of code from the compiler that didn't need to be there. It's easier to maintain when its in grain. And we should probably be reserving primitives for things with corresponding wasm instructions. 
#### Unreachable over panic in runtime mode.
I put up a pr here [#2382](https://github.com/grain-lang/grain/pull/2382) that stubs panic with unreachable in runtime mode allowing us to use higher level features like `arr[x]` syntax without generating invalid wasm.
### Other Stuff

#### Grain v0.8
We discussed this a little already.

I was hoping we could have a discussion on the release date for grain v0.8.

I think my only blocker is that we should make sure the wit-bindings are up to date which i'm hoping I can put some time into throughout april. 

Beyond that I just wanted to mention that we probably need to take another look over the website and make sure it's ready to go along with 0.8. I'll give the docs a review and make sure they are up to date. 

#### DynamicArray

When I was working on some data structures the other day I noticed we don't have a `Vector` library, I was hoping to implement one after we merge the gc pr. (I'm just waiting because I figure were going to wait to merge it and I don't want to design it against linear memory).

My hope was I implemented a really low level `Vector` library for the runtime in my `Grain-ToString` work that I would like to merge in, and I was hoping to re-use this implementation, I want to put the `Vector` library in the runtime so it can be used by marshal and print for cycle tracking and then have a new module in the stdlib.

```
module DynamicArray

abstract record DynamicArray<a> {
  data: WasmArrayRef,
  size: Number
}


provide let make = () => DynamicArray<a>
```

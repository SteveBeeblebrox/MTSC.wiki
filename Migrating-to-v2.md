***This article describes upcoming changes***
# Preprocessor
Older versions of MTSC used a C like preprocessor; however, new versions provide one more like Rust's proc_macro functions.

```ts
///#include "file.ts"
include!!('file.ts');

///#include <file.ts>
// NOT IMPLEMENTED

///#embed 'file.bin'
embed!!('file.bin')

///#error Error Text
error!!('Error Text')

///#warning Warning Text
warning!!('Warning Text')

///#pragma ...
_Pragma("...")
__pragma(...)
pragma!!(...)

///#pragma once
pragma!!(once)

///#pragma region
pragma!!(region)

///#pragma endregion
pragma!!(endregion)

///#if EXPR
A
///#elif EXPR
B
///#else
C
///#endif
if(cexpr!!(EXPR)) {
    A
} else if(cexpr!!(EXPR)) {
    B
} else {
    C
}

console.log(__TIME__)
console.log(cexpr!!(new Date().toTimeString().split(' ')[0]))

console.log(__DATE__)
console.log(cexpr!!(new Date().toDateString().slice(4)))
// not identical, but close
```
define/undef

## Removed Features
The following features have been removed:
+ `///#pragma mtsc eval(arg)`
+ `///#pragma mtsc line(arg)`
+ `///#line`
+ `///#include_next`
+ `__DATE__`, `__TIME__`
+ `__NEWLINE__`
+ `__has_include()`
+ `///#ifdef`, `///#ifndef`
+ `__func__`
+ C Digraphs


## Unimplemented Features
The following features are currently missing but will be added back later:
+ `__BASE_FILE__`
+ `__INCLUDE_LEVEL__`
+ `__MAIN__`
+ `__MTSC_VERSION__`
+ `///#include <file>`
+ `defined()`

## New Features
+ `env!!(name)`
+ `strc!!(expr)`
+ `cexpr!!(expr)`
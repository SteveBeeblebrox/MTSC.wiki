# Preprocessing Files
MTSC includes a heavily modified C/C++ preprocessor based on [Boost Wave](https://github.com/boostorg/wave). For compatibility, it is gated behind the `-p/--preprocessor` CLI flag. Since `#abc` is already valid JavaScript for ES6 private class fields, MTSC instead looks for preprocessor directives within single-line triple-slash comments (e.g. `///#define ...`).

## Directives
The following is a list of supported preprocessor directives that behave like their C/C++ counterparts.

### Macros
+ `///#define`
+ `///#undef`

### Control
+ `///#if`
+ `///#ifdef`
+ `///#ifndef`
+ `///#else`
+ `///#elif`
+ `///#endif`

### Misc
+ `///#error`
+ `///#warning`
+ `///#line`
+ `///#pragma`

## Macros
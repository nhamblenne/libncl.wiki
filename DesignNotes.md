# NCL Design Notes

## Lexical structure

* UTF-8 Unicode encoding. I don't want to have to think about other cases, Unicode is already hard enough and I'll get it wrong as I'm not really competent about it. And I'm no more competent for other encodings.

* No non-ASCII outside strings and comments. Again, I don't want to have to think about other cases, and I'm not competent. When the language stabilize and if there is an interest, looking at UAX#31 is a possibility.

* No token span more than a line. This is so that tools which understand the lexical structure of NCL such as editors can always split a line into tokens without looking at what is before the line. Currently there is no multi-line strings, it there is a need it should be done in the [Zig's way](https://ziglang.org/documentation/master/#Multiline-String-Literals) (I always wanted to avoid tokens spanning multiple lines, I love Zig's solution to for multiline string literals).

* Room for extension. Using C and C++ ppnumber technique of tokenizing widely with only a subset of the potential spelling meaningful. Identifiers, strings and numbers may not abut each other. Operators are anything composed of a given set of characters. Some other reserved tokens. These should offer room for extension even after the language is frozen enough that compatibility is an issue (if that time ever come).

* String interpolation is handled at tokenizing time by splitting strings. That forces the use of a relatively heavy syntax (use of `$(` and `)$`) but it seems better than the alternative ways I've though of.

## Sources of inspiration

There are a lot of languages which have features that I find interesting, but the only feature of NCL I can point to a sure source is the multi-line strings which are coming from Zig. But Ada, Algol, Algol 68, C, C++, Lua, Pascal, shells, TCL and others have for sure been a source of inspiration; I don't claim to have invented anything but a combination of exiting ideas.
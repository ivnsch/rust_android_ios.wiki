# Debugging Rust

TODO

# Inspecting .so files

### Using [nm](https://en.wikipedia.org/wiki/Nm_(Unix)) (Unix)

Show external symbols:
```
nm -g libmobcore.so
``` 
This can be useful e.g. if you want to check that the library was generated correctly / contains the symbols from your sources.

Example part output of libmobcore.so generated in this project:

```
000000000001ab70 T Java_com_schuetz_rust_1android_1ios_MyRustStruct_do_1greet
000000000001ae70 T Java_com_schuetz_rust_1android_1ios_MyRustStruct_do_1observe
```

Here we see the functions `greet` and `observe` we declared in [lib.rs](https://github.com/i-schuetz/rust_android_ios/blob/master/src/lib.rs)

You can do a quick check for a method using `grep`:

```
nm -g libmobcore.so | grep greet
``` 












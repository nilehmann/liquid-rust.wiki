* A ``` `Vec` is and always will be a (pointer, capacity, length)
 triplet```. 

* The pointer and the capacity are abstracted in the `RawVec` struct which is ```A low-level utility for more ergonomically allocating, reallocating, and deallocating a buffer of memory on the heap without having to worry about all the corner cases involved```.

* `Vec` should maintain as invariant that the length of the vector is always less than or equal to the capacity of the buffer.

```rust
pub struct Vec<T> {
    buf: RawVec<T>,
    len: usize,
}
```
src: https://github.com/rust-lang/rust/blob/master/src/liballoc/vec.rs#L297

## Use of unsafe code

`Vec` uses unsafe code for a number of reasons:

* `RawVec` internally uses unsafe code because allocating memory safely requires ensuring some constraints about the memory layout. I believe one should be able to guarantee these constraints statically as they are (mainly) arithmetic constraints (see [Layout](https://doc.rust-lang.org/std/alloc/struct.Layout.html) for example). `RawVec` also relies on a low-level API for allocating memory which allows allocating arbitrary layouts. Using a higher-level API for allocating layouts consistent with some type should reduce the need for unsafe code.
* Rust cannot keep track of uninitialized memory in a dynamically allocated array and must resort to unsafe code when moving things in (e.g. [push](https://github.com/rust-lang/rust/blob/master/src/liballoc/vec.rs#L1162)) and out (e.g. [pop](https://github.com/rust-lang/rust/blob/master/src/liballoc/vec.rs#L1189)) of a vector.

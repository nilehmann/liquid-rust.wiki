A [`Vec`](https://github.com/rust-lang/rust/blob/master/src/liballoc/vec.rs#L297) `is and always will be a (pointer, capacity, length) triplet` and it is defined as:

```rust
pub struct Vec<T> {
    buf: RawVec<T>,
    len: usize,
}
```
The pointer and capacity are abstracted in [`RawVec`](https://github.com/rust-lang/rust/blob/master/src/liballoc/raw_vec.rs#L45) which deals with the low-level details of ```allocating, reallocating, and deallocating a buffer of memory on the heap without having to worry about all the corner cases involved```. The crucial invariant maintained by `Vec` is that `len` is always less than or equal to the capacity of `buf`.

## Use of unsafe code in `Vec`
Here are some examples of unsafe code in the implementation of `Vec`.

### `RawVec`
`RawVec` internally uses unsafe code because allocating memory safely requires ensuring some constraints about the memory layout. I believe one should be able to guarantee those constraints statically as they are arithmetic constraints (see [Layout](https://doc.rust-lang.org/std/alloc/struct.Layout.html) for example). `RawVec` also relies on a low-level API which allows allocating arbitrary memory layouts. Using a higher-level API should reduce the need for unsafe code.

### `push`
```rust
pub fn push(&mut self, value: T) {
    // This will panic or abort if we would allocate > isize::MAX bytes
    // or if the length increment would overflow for zero-sized types.
    if self.len == self.buf.capacity() {
        self.reserve(1);
    }
    unsafe {
        let end = self.as_mut_ptr().add(self.len);
        ptr::write(end, value);
        self.len += 1;
    }
}
```
Push uses two unsafe functions:
* `(*mut T)::add` is unsafe because in general pointer arithmetic can have [undefined behavior](https://doc.rust-lang.org/std/primitive.pointer.html#safety-4)
* `ptr::write` is unsafe, because writing to a pointer is undefined if the pointer is not [valid](https://doc.rust-lang.org/std/ptr/index.html#safety) for write.

Both of these uses are safe if the condition `len` < `cap` holds. Note however that while writing within the bounds of an allocation is safe, it could leak if the location is initialized and we don't call drop on the value. Leaking is not considering unsafe in rust [[1](https://doc.rust-lang.org/nomicon/leaking.html), [2](https://doc.rust-lang.org/book/ch15-06-reference-cycles.html)], but rust prevents leaks in most of the cases by tracking uninitialized memory at runtime (see [drop flag](https://doc.rust-lang.org/nomicon/drop-flags.html)).

### `pop`
```rust
pub fn pop(&mut self) -> Option<T> {
    if self.len == 0 {
        None
    } else {
        unsafe {
            self.len -= 1;
            Some(ptr::read(self.get_unchecked(self.len())))
        }
    }
}
```
Pop uses two usafe functions:
* `get_unchecked` is evidently unsafe and is used here for efficiency.
* `ptr::read` is unsafe if the pointer is not [valid](https://doc.rust-lang.org/std/ptr/index.html#safety) for read.

In this case, these uses are safe if the condition `len` < `cap` holds and the memory at `len` is initialized. Note that moving the last element from the vector leaves the location logically uninitialized.

### `insert`
```rust
pub fn insert(&mut self, index: usize, element: T) {
    let len = self.len();
    assert!(index <= len);

    // space for the new element
    if len == self.buf.capacity() {
        self.reserve(1);
    }

    unsafe {
        // infallible
        // The spot to put the new value
        {
            let p = self.as_mut_ptr().add(index);
            // Shift everything over to make space. (Duplicating the
            // `index`th element into two consecutive places.)
            ptr::copy(p, p.offset(1), len - index);
            // Write it in, overwriting the first copy of the `index`th
            // element.
            ptr::write(p, element);
        }
        self.set_len(len + 1);
    }
}
```
Insert uses unsafe code for efficiency and it could be written using safe code. The following function is also O(n) but it moves elements one at a time instead of using a single `copy` operation.
```rust
pub fn insert(&mut self, index: usize, element: T) {
    v.push(element);
    for j in (index..self.len - 2).rev() {
        v.swap(j, j + 1);
    }
}


 


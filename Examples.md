```rust

/**@ type Range = {v: (i32, i32) | v.0 <= v.1} @*/

/**@ (lhs:Range, r: {Range | lhs.1 >= rhs.0 && lhs.1 >= rhs.0}) -> Range @*/
union(lhs: (i32, i32), rhs: (i32, i32)) -> (i32, i32) {
  (min(lhs.0, rhs.0), max(lhs.1, rhs.1))
}

/**@ (r: Range, d: i32) @*/
move(r: &mut (i32, i32), d: i32) {
  r.0 += d;
  r.1 += d;
}

fn () {
  let r1 = (0, 5);
  let r2 = (10, 15);
  move(&mut r, 5);
  union(r1, r2);
}
```
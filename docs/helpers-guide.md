# Advent of Code helpers: build them yourself

Nov 28, 2026 · A guide to the top three helpers for your aoc repo, about two hours in all

Each section says why the helper matters, the steps in your repo, code sketches for you to type and adapt, a quick check that it works, and what to read if you want more. Do them in this order, because each one makes the next more pleasant.

| Helper | Time | What you get |
| --- | --- | --- |
| 1. Fast builds by default | 15 min | `cargo run` runs at near release speed and still catches overflow |
| 2. Pick your crates | 30 min | itertools, regex, rayon and rustc-hash, reachable from every day |
| 3. Grid debug printing | 1 hour | Print a grid with a path or points highlighted |

## Before you start

- **Work in `2025/`.** That folder is the Cargo workspace, and `2025/Cargo.toml` is the workspace root. Every day folder and `aocutils` are members of it.
- **Merge your open inputs pull request first (TheToolbox/aoc #1).** It creates `2025/.cargo/config.toml` with the `cargo aoc` alias. Section 1 can add to that file, so merging first avoids a conflict later.
- **Day 8 doesn't compile yet.** It calls `i64::pow(..., 0.5)`, and `pow` only takes an integer exponent. Until you fix it or drop it from `members`, `cargo build --workspace` fails, so build one day at a time with `-p`, for example `cargo run -p solution9 -- 1 9/input.txt`. (The fix, if you want it: compute the squared distance with integer math and compare squared distances, or cast to `f64` and call `.sqrt()`.)

## 1. Fast builds by default (15 min)

**Why it matters.** Debug builds skip optimization, and on tight loops they can run 10 to 50 times slower than release builds. That's the difference between a brute-force part 2 finishing in a second or in a minute. But debug builds also keep **overflow checks** on, and in Advent of Code those catch real bugs, like an `i32` that quietly wraps when part 2's numbers get big. Release builds turn the checks off. You want both: optimized code with the checks still on.

**The approach.** Optimize the `dev` profile. `cargo run` and `cargo test` stay the commands you already type, they just get fast, and overflow and debug assertions stay on because those are on by default in `dev`.

**Steps**

1. Open `2025/Cargo.toml` (the workspace root, not a day's own file).
2. Add a `dev` profile below the `[workspace]` table:

```toml
[profile.dev]
opt-level = 3        # optimize like release
# overflow-checks and debug-assertions stay on (dev defaults)
```

3. Build a day and time it before and after, for example `time cargo run -p solution9 -- 2 9/input.txt`.

**Things to know**

- **Profiles only count at the workspace root.** A `[profile]` table in `9/Cargo.toml` is ignored, and Cargo warns you about it.
- **Compiles get a little slower.** For a project this size that's a second or two. If you ever want to step through code in a debugger, drop to `opt-level = 1`, which keeps variables easier to inspect.
- **The other way to do it:** leave `dev` alone, add `overflow-checks = true` under `[profile.release]`, and add an alias like `r = "run --release"` to `2025/.cargo/config.toml`. That works too, but you have to remember to type `cargo r`, and `cargo test` stays slow. The `dev` change needs no new habit.

**Check that it worked.** Put this in a scratch test and run `cargo test`. It should panic with "attempt to add with overflow", which shows the checks survived the optimization:

```rust
#[test]
fn overflow_is_caught() {
    let x: i32 = std::hint::black_box(i32::MAX);
    let _ = x + 1;
}
```

(`black_box` stops the compiler from spotting the overflow at compile time, so the check happens at run time.)

**Read more:** [Cargo profiles](https://doc.rust-lang.org/cargo/reference/profiles.html). The sections on `opt-level`, `overflow-checks` and the default `dev` profile are the ones that matter here.

## 2. Pick your crates (30 min)

**Why it matters.** `aocutils` has no dependencies yet, so every pair loop, number scrape and hash map is hand-written. Four crates cover most of that. This also takes care of the "pairs iterator" idea from your list, since itertools already has it.

**The approach.** Add the crates to `aocutils` and re-export them from a small `prelude` module. Each day already depends on `aocutils` (your `setup_new_day.sh` adds it), so one `use aocutils::prelude::*;` line gives every day the whole set, and you never edit a day's `Cargo.toml`.

**Steps**

1. From `2025/`, add the crates to `aocutils`. `cargo add` picks the current versions for you:

```sh
cargo add -p aocutils itertools regex rayon rustc-hash
```

2. In `aocutils/src/lib.rs`, next to the existing `pub mod` lines, re-export the crates and add a prelude:

```rust
pub use itertools;
pub use rayon;
pub use regex;
pub use rustc_hash;

pub mod prelude {
    pub use itertools::Itertools;          // adds methods to every iterator
    pub use rayon::prelude::*;             // par_iter() and friends
    pub use regex::Regex;
    pub use rustc_hash::{FxHashMap, FxHashSet};
}
```

3. In `setup_new_day.sh`, add `use aocutils::prelude::*;` to the template under the other `use` lines, so new days start with it.
4. Macros don't come through the prelude. For itertools' `iproduct!`, write `aocutils::itertools::iproduct!(...)` or add `use aocutils::itertools::iproduct;`.

**What each crate is for in Advent of Code**

**itertools.** Bringing the `Itertools` trait into scope adds these methods to every iterator:

| Method | Use it for |
| --- | --- |
| `tuple_combinations::<(_, _)>()` | Every pair of items, each pair once (your pairs idea) |
| `tuple_windows::<(_, _)>()` | Sliding windows of neighbors, like `windows(2)` but on any iterator |
| `collect_tuple()` | Turn `"3,5".split(',')` into `Some((a, b))` in one call |
| `cartesian_product()` / `iproduct!` | Every combination across two or more ranges |
| `counts()` | A frequency map of items in one call |
| `sorted_by_key()`, `minmax()`, `positions()` | Sort inline, get min and max in one pass, find indexes of matches |

**Try it on your own code:** day 9 part 1 is a double loop over every pair of points. Rewrite it as `points.iter().tuple_combinations()`, then `.map(...)` to the rectangle area and `.max()`. Your loop starts `j` at `i`, so it also pairs each point with itself. `tuple_combinations` skips those, which doesn't change the maximum. Day 9 part 2's `points.windows(2)` is a natural spot for `tuple_windows` too.

**regex.** Most useful for one helper you'll reach for nearly every day: pull every signed number out of a line, whatever the format around it. Sketch:

```rust
use std::sync::LazyLock;
use regex::Regex;

static INT: LazyLock<Regex> = LazyLock::new(|| Regex::new(r"-?\d+").unwrap());

pub fn ints(line: &str) -> Vec<i64> {
    // find_iter walks every match; parse each one
    todo!()
}
```

The `LazyLock` builds the regex once on first use. Compiling a regex inside a loop that runs a thousand times is a classic slow spot. `ints` belongs in `aocutils/src/parsing.rs`.

**rayon.** When each item can be handled on its own, change `.iter()` to `.par_iter()` and the work spreads across your cores. Ending with `.sum()`, `.max()` or `.count()` works the same way. Two rules: the closure can't mutate shared state (no pushing into an outer `Vec`), and it shines when each item is heavy, like brute-forcing many starting points. For cheap work the thread overhead can make it slower. An iterator that isn't a slice or `Vec`, like `tuple_combinations()`, can still go parallel with `.par_bridge()`.

**rustc-hash.** `FxHashMap` and `FxHashSet` are drop-in replacements for the standard ones with a much faster hash, especially for integer and `Point` keys. Create them with `FxHashMap::default()` (there's no `new()`). The trade-off is that the standard library's hash resists deliberately crafted keys and Fx doesn't, which only matters for servers handling untrusted input, not for puzzles. Your `Point` already derives `Hash`, so `FxHashSet<Point>` works as is.

**Check that it worked.** In any day, add `use aocutils::prelude::*;` and write `let pairs = (1..=4).tuple_combinations::<(_, _)>().count();`. It should be 6.

**Read more**

- [Itertools trait](https://docs.rs/itertools/*/itertools/trait.Itertools.html): skim the method list once, so you recognize them in December.
- [regex crate](https://docs.rs/regex): the opening examples cover `find_iter` and `captures`.
- [rayon crate](https://docs.rs/crate/rayon/latest): the README shows the `par_iter` swap.
- [rustc-hash crate](https://docs.rs/rustc-hash) and the [Rust Performance Book on hashing](https://nnethercote.github.io/perf-book/hashing.html), which explains when a faster hash is worth it.
- [Cargo workspaces](https://doc.rust-lang.org/cargo/reference/workspaces.html), if you'd rather pin shared versions in `[workspace.dependencies]` instead of re-exporting.

## 3. Grid debug printing (1 hour)

**Why it matters.** On grid days the bug is usually visible the moment you see the path: it turned the wrong way, leaked through a wall, or missed a cell. `Grid2D` already prints itself through its `Display` impl, but it can't show anything on top of the grid. This adds an overlay.

**The approach.** One general method that takes a closure. For each cell, the closure returns `Some(text)` to draw something in place of the cell, or `None` to draw the cell as usual. Small helpers built on it cover the common cases.

**Steps**

1. In `aocutils/src/grid.rs`, add a new `impl` block. It needs `T: fmt::Display`, like the existing `Display` impl, rather than going in the `T: Clone` block:

```rust
impl<T: fmt::Display> Grid2D<T> {
    /// Draw the grid, letting `overlay` replace any cell.
    pub fn render_with<F>(&self, overlay: F) -> String
    where
        F: Fn(usize, usize, &T) -> Option<String>,
    {
        let mut out = String::new();
        for (row, cells) in self.data.iter().enumerate() {
            for (col, cell) in cells.iter().enumerate() {
                // your part: push overlay's text if Some, else the cell itself
            }
            out.push('\n');
        }
        out
    }
}
```

2. Add a helper that highlights a set of cells in color. Terminals color text with ANSI escape codes: one code switches the color on and another resets it.

```rust
const RED: &str = "\x1b[1;31m";   // bold red
const RESET: &str = "\x1b[0m";

pub fn render_highlight(&self, cells: &HashSet<(usize, usize)>) -> String {
    self.render_with(|r, c, v| {
        cells.contains(&(r, c)).then(|| format!("{RED}{v}{RESET}"))
    })
}
```

3. Bridge to `Point`. Your `Point` uses `x` for the column and `y` for the row, while the grid indexes `(row, col)`. A one-line conversion, `(p.y as usize, p.x as usize)`, lets you pass a path of points. This is the same swap the to-do list on your other branch complains about, so it's worth writing once here.
4. Print to stderr with `eprint!`, so stdout still carries only the answer. Gate it so it doesn't run on real input by accident, for example `if std::env::var("AOC_DEBUG").is_ok() { eprint!("{}", grid.render_highlight(&path)); }`, then run with `AOC_DEBUG=1 cargo run ...`.

**Stretch goals, if you have time left**

- **Animation:** print `\x1b[2J\x1b[H` (clear the screen, cursor to the top) before each frame and sleep briefly between frames. It's great for watching a flood fill on a small example.
- **A window:** on a big grid, render only the rows and columns within a few cells of a point, so it fits your terminal.
- **Several colors:** let the closure choose the color, for example walls dim and the path red.

**Check that it worked.** Write a test that leaves color out, so the expected string is easy to type:

```rust
#[test]
fn overlay_marks_center() {
    let g = Grid2D::from_char_string("...\n...\n...");
    let s = g.render_with(|r, c, _| (r == 1 && c == 1).then(|| "#".to_string()));
    assert_eq!(s, "...\n.#.\n...\n");
}
```

**Read more:** an [ANSI escape code cheat sheet](https://gist.github.com/fnky/458719343aabd01cfb17a3a4f7296797), for other colors, bold and moving the cursor.

## When you're done

- Commit on a branch and merge as usual. The day templates pick up the prelude from then on.
- The rest of your list, if you have time before December 1: a memoize helper (1 to 2 hours) and coordinate compression with polygon math (2 to 3 hours). The bigger to-do list on your `claude/exciting-edison-j478d6` branch has more, like running both parts by default and an `--example` flag.

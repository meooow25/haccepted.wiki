## Sorting

[`Data.List.sort`](https://hackage.haskell.org/package/base-4.15.0.0/docs/Data-List.html#v:sort) is very slow. A simple
faster alternative is using [`Data.Sequence.sort/unstableSort`](https://hackage.haskell.org/package/containers-0.6.5.1/docs/Data-Sequence.html#v:sort).

```hs
import Data.Foldable (toList)
import qualified Data.Sequence as Seq

sort :: Ord a => [a] -> [a]
sort = toList . Seq.unstableSort . Seq.fromList
```

If you need to be even faster and the [`vector-algorithms`](https://hackage.haskell.org/package/vector-algorithms) package
is available, convert to a mutable unboxed/boxed vector and sort using an algorithm of choice.  
If `vector-algorithms` is not available (which is usually the case), you can use the mergesort implementations in
[Sort.hs](https://github.com/meooow25/haccepted/blob/master/src/Sort.hs).

`Data.List.sort` is lazy, so a rare situation in which it can be the best choice is when you want to consume a small number of elements from
the front of the sorted list.

Below is a summary of some sorting methods benchmarked [here](https://gist.github.com/meooow25/b970d33913e05ec0925bdaef5f65d372), on a list
of length $2\cdot{10}^5$.

|                             | `[Int]`  | `[(Int, Int)]` |
| --------------------------- | -------- | -------------- |
| Data.List.sort              | 246.3 ms | 274.6 ms       |
| Seq sort                    | 169.8 ms | 202.0 ms       |
| IntMap sort                 | 147.1 ms | N/A            |
| Map sort                    |          | 269.9 ms       |
| Unboxed vector sort         | 20.01 ms | 34.96 ms       |
| haccepted unboxed mergesort | 35.72 ms | N/A            |
| haccepted boxed mergesort   |          | 106.1 ms       |

## Unwanted sharing

This can be encountered when writing nested loops, such as for dynamic programming or Floyd-Warshall. Consider the following code,
which appears fine.
```hs
import Control.Monad.ST
import Data.Array.ST
import Data.Foldable

nestedLoops :: Int -> Int -> Int
nestedLoops n m = runST $ do
    a <- newArray (0, 0) 0 :: ST s (STUArray s Int Int)
    for_ [1..n] $ \i ->
        for_ [1..m] $ \j ->
            writeArray a 0 $ i + j
    readArray a 0
```
Unfortunately it runs poorly.

We expect the compiler to turn the lists `[1..n]` and `[1..m]` into simple loops, but here it decides to share the inner list `[1..m]`.
Note that this only happens if the inner list _can_ be shared. There would no problem if the inner list was `[i..m]`, for instance.

There are two ways to avoid this as far as I know.  
One is to simply not use a list. With something like the `loop` combinator below, `for_ [1..m]` can replaced with `loop 1 m`.
```hs
loop :: Applicative f => Int -> Int -> (Int -> f a) -> f ()
loop l r f = go l where go i = when (i <= r) (f i *> go (i + 1))
```
Another way is to compile with [`-fno-full-laziness`](https://ghc.gitlab.haskell.org/ghc/doc/users_guide/using-optimisation.html#ghc-flag--ffull-laziness), by putting `{-# OPTIONS_GHC -fno-full-laziness #-}` at the top of the file. This will apply to the entire file, so
it can affect other places where you may _want_ this optimization.

The possibly negative effect of `-ffull-laziness` is a known issue. See
* [-ffull-laziness does more harm than good](https://gitlab.haskell.org/ghc/ghc/-/issues/8457)
* [Sharing, Space Leaks, and Conduit and friends](https://www.well-typed.com/blog/2016/09/sharing-conduit)
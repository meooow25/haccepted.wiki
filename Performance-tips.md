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

## Fold after traverse

Consider that you want to strict fold over a list of values after traversing it using `traverse`, `for` or `sequenceA` (or their monadic versions). As a simple example, you want the sum of the elements in a mutable array of `Int`s.
```hs
sum <$> traverse (readArray a) [1..n]
```
This is... not good. It is much more performant to `foldM` directly.
```hs
foldM (\acc i -> (acc+) <$!> readArray a i) 0 [1..n]
```
Since this comes up once in a while, we can have a convenient definition:
```hs
foldlMapM' :: (Monad m, Traversable t) => (b -> a -> b) -> b -> (c -> m a) -> t c -> m b
foldlMapM' f z g = foldM (\acc x -> f acc <$!> g x) z
```
And use it as:
```hs
foldlMapM' (+) 0 (readArray i) [1..n]
```

### Sidenote on mutable vectors

[`Data.Array.MArray`](https://hackage.haskell.org/package/array-0.5.4.0/docs/Data-Array-MArray.html) offers the functions
```hs
getElems :: (MArray a e m, Ix i) => a i e -> m [e] 
getAssocs :: (MArray a e m, Ix i) => a i e -> m [(i, e)] 
```
Be careful when using them, because they suffer from the same issue.

If you're using mutable vectors from [`vector`](https://hackage.haskell.org/package/vector), you can fold over them directly using provided functions, so that's great.  

### Benchmarks

[Source](https://gist.github.com/meooow25/d05804bacd2fec9d99e5794d54a6b864)
|                                                        |          |
| ------------------------------------------------------ | -------- |
| `sum <$> mapM (readArray a) [1..n]`                    | 398.8 ms |
| `foldM (\acc i -> (acc+) <$!> readArray a i) 0 [1..n]` | 84.35 ms |
| `foldlMapM' (+) 0 (readArray a) [1..n]`                | 82.80 ms |
| `Vector.Unboxed.Mutable.foldl' (+) 0 a`                | 29.55 ms |

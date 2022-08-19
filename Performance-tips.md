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

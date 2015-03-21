# GHCi & Bindings

````haskell
let x = 4
let y = 9
let pi = 3.141592
txt <- readFile "Hello"
````

# Int, Bool, Numbers

````haskell
let x = 4.0
let pi = 3.14
pi * r * r
let x = pi * r * r
let z = 10 < 5
````

# Lists and Tuples (Compounds)

````haskell
("Hello" ++ "World", 4 * 7)
[1..10]
take 5 [1..10]
drop 5 [1..10]
let xs = 1 : 2 : xs
````

# Functions

````haskell
let f x = x * x
let area x = pi * r * r
````

# Pattern matching and recursion

````haskell
let sort [] = [] ; sort (x:xs) = sort (filter (< x) xs) ++ [x] ++ sort (filter (>= x) xs)
````
# Types

Everything has a type!

````haskell
:t xs
:t txt
:t take
````

# Polymorphism

````haskell
:t fst
:t head
:t tail
````

# Currying

````haskell
let f a b = a + b :: Int
let g (a,b) = a + b :: Int
:t take 5 
````

# Eq, Ord, Show

````haskell
:t (+)
:t (==)
:t (>)
:t show
````
# Matrix Multiply In Haskell

````haskell
-- | 'mm' is the 2D matrix multiply.
mm :: ( Bounded m, Ix m
      , Bounded n, Ix n
      , Bounded o, Ix o
      , Num a) => Matrix (m,n) a -> Matrix (n,o) a -> Matrix (m,o) a
mm a b = forAll $ \ (i,j) -> sum [ a ! (i,r) * b ! (r,j) | r <- universe ]
````

# Map and Higher Order Functions

````haskell
map and filter
(.)
````

# GHC

There is a compiler, this is the principal way of using Haskell.

# Data types

````haskell
data X = A | B | C Int | D Int Bool
````

# Concept of a Wrapper

````haskell
data List a = List (Int -> a)
````

These wrappers can be designated to have no runtime cost.

# Functors and Monads

````haskell
fmap :: Functor f => (a -> b) -> f a -> f b
(>>=) :: Monad m => m a -> (a -> m b) -> m b
````

# Monads

````haskell
State Monad
Exception Monad
Set Monad
IO Monad
````
# Proofs

````haskell
:: Int -> Int -> Double
````

This can **never** write to the screen.

# DSLs

## IO

````haskell
main = do 
  str <- getLine
  print str

head [print "Hello", print "World"]
````

## Arithmetic

````haskell
data Arith = Add Arith Arith | Val Int deriving Show
instance Num Arith where {(+) = Add ; fromInteger = Val . fromIntegral  }
eval :: Arith -> Int
````


# Interim Conclusion

Welcome to 1998! Many innovations since then
 * type functions & kinds
 * GADTs
 * Stream Fusion
 * Iterators
 * HERMIT!

# Example of Sunroof / Blank Canvas

(Live Demo)

# Example of Cloud Haskell

(Live Demo)



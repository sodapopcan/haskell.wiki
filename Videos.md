* [Haskell Tutorial](https://www.youtube.com/watch?v=02_H3LjqMr8)
  * This clarifies some stuff from LYAH and works at lightning speed.  It's actually a pretty nice video.

* [Functional architecture - The pits of success](https://www.youtube.com/watch?v=US8QG9I1XW0)
  * Answered my question about where impure functions (mostly IO) are called which is at the boundary of the app.

* [Modeling Data in Haskell for Beginners](https://www.youtube.com/watch?v=p-NBJm0kIYU&t=43s)
  * Clarified how all functions are actually unary
    * `f :: Int -> Int -> Int` is like `f :: Int -> (Int -> Int)` ie, if you were to call `f` with one only argument (curry it), you would get back a function of with the type `f :: Int -> Int`
    * The last `Int` is the return type—he did talk about intermediary return types here but I don't understand that yet
  * A "witness" is a data constructor that takes no arguments that "witnesses" that its data constructor does
  * A little confused by the nested tuple stuff for anonymous `type` definitions
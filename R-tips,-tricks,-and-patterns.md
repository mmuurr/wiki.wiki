# jsonlite

## Prevent Re-Serializing Already-JSON Strings

Already have a JSON string that you want to 'attach' to an R object prior to JSON serialization?
```R
my_obj <- list(
  foo = 1:3,
  bar = "some field"
)
baz <- '{"key1":"value1", "key2":"value2"}'  ## baz is already a JSON string

## add the "json" class to baz (if it's not already).
class(baz) <- c("json", class(baz))

## attach baz to my_obj:
my_obj$baz <- baz

## now use the `json_verbatim` parameter, which can be found in jsonlite here: R/asJSON.json.R
jsonlite::toJSON(my_obj, auto_unbox = TRUE, json_verbatim = TRUE)
```

# Trailing Commas

I generally prefer leading commas, e.g.
```R
list(
  foo = 1:3
 ,bar = 3:1
)
```
But many editors don't like this formatting, instead preferring trailing commas, e.g.
```R
list(
  foo = 1:3,
  bar = 3:1
)
```
But now let's say I want to add `baz` to this list ... in practice I often forget to add the trailing comma to the `bar` line. Adding one item requires editing two items!
Some languages (JavaScript, Python) support dangling (or "final") commas, but R doesn't natively support this.

Perhaps there's a high-level way to do this in R (i.e. one that doesn't require adjusting the lexer/parser or other parts of the R interpreter)?
Here's a function wrapper that supports dangling commas:
```R
allow_dangling_comma <- function(fun) {
  function(...) {
    arg.list <- as.list(sys.call())[-1L]
    len <- length(arg.list)
    if (len > 1L) {
      last <- arg.list[[len]]
      if (missing(last)) {
        arg.list <- arg.list[-len]
      }
    }
    do.call(fun, arg.list)
  }
}
```
One can use this with `list()`, e.g. by simply redefining `list`:
```R
list <- allow_dangling_comma(base::list)
```
Now this works:
```R
list(
  foo = 1:3,
  bar = 3:1,
)
```
How to apply this to any/every function? That's still unknown to me.
Also dangling commas seem to break many editors with R modes about as often as the leading commas do, too, so 🤷 .
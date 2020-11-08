# jsonlite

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

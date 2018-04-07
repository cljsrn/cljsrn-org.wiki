Tips suggested by @jeaye (in Slack) to avoid the externs problem of Clojurescript.

1. Use [cljs-oops](https://github.com/binaryage/cljs-oops)
2. Enable `:infer-externs`

The `cljs-oops` has a very good introduction on the benefits of using it instead of clojurescript native `.-` field access operator
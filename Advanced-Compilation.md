Even though code size may not be a huge issue with mobile apps, advanced compilation can reduce launch latency, especially on older devices. For example, timings on an iPad 2 for a ClojureScript + React Native app compiled with `:simple` result in 3-second launch latency, while `:advanced` reduces this to 2 seconds. 

The topics discussed at [Advanced Compilation](https://clojurescript.org/reference/advanced-compilation) are applicable.

Simply including [`react-native-externs`](https://github.com/mfikes/react-native-externs) as a dependency can cover React Native itself, but you need to be sure to deal with the name shortening that may occur for other 3rd party components you might be using.

Tips suggested by @jeaye (in Slack) to avoid the externs problem of Clojurescript.

1. Use [cljs-oops](https://github.com/binaryage/cljs-oops)
2. Enable `:infer-externs`

The `cljs-oops` has a very good introduction on the benefits of using it instead of clojurescript native `.-` field access operator
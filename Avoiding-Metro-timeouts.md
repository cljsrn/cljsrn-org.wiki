[Metro](https://github.com/facebook/metro) transforms your JS (your compiled ClojureScript) using [babel](https://babeljs.io/). This process is terribly slow. If you run into issues with the transformation timing out, as shown by the following error message, then you can work around it with a patch:

```text
Error: TimeoutError: transforming .../index.android.js took longer than 301 seconds.
```

The patch, which you can add as part of your build script, is to have metro wait longer than 5 minutes to transform. You can specify any value, in seconds, you want here, but this should be sufficient even for large applications.

```bash
metro=../node_modules/metro-bundler/src/JSTransformer/index.js
sed -i 's/\(TRANSFORM_TIMEOUT_INTERVAL\) = .*;/\1 = 901000;/g' "$metro" || true
```

A relevant Metro ticket for this is here: https://github.com/facebook/metro/issues/111
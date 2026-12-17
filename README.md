# wings-json 0.0.1

Typed JSON fields, limits and projection in Wings.

`int_field(doc, key)` and `str_field(doc, key)` return `null` on a missing field or type mismatch. Use `integer(doc, key, minimum, maximum)` for inclusive bounds and `text(doc, key, max_bytes)` for a UTF-8 byte limit.

`project(doc, required)` copies just the named fields. It rejects a non-object or missing key but preserves a present JSON null.

## Use with Wings 0.0.6

From an application, set `COMMIT` to a reviewed 40-character commit from this repository. See the [example](examples/check/main.wings) for imports.

```sh
wings fetch . --add data "https://github.com/wings-lang/wings-json/archive/$COMMIT.tar.gz"
wings fetch . --vendor
wings check . --frozen
```

To check this checkout locally, run the following from its root. Expect `{"reply":true}`.

```sh
wings check .
echo '{"message":"check","args":[]}' | wings run examples/check
```

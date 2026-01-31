

# malle

**`malle`** is the main factory function for creating instances of `MalleClass`.

---

## Quick Example

```js
import malle from "@briklab/malle";

function foo(...args) {
  const result = malle()
    .expect({ name: "stri", type: "string" })
    .guess(args);

  // result is an object with schema keys
  return Number(result.stri);
}

foo("lol");   // NaN
foo("101");   // 101
```

---

## Returns

* **[MalleClass](MalleClass)** — Instance of the main `MalleClass`, which provides `.expect()` and `.guess()` for argument parsing.


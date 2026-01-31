

# Loose Mode vs Strict Mode

`MalleClass` supports **two runtime argument parsing modes**:

* **Strict Mode (`"strict"`)** – default, exact mapping
* **Loose Mode (`"loose"`)** – flexible mapping for user input

These modes determine how `.guess()` maps runtime arguments to schema definitions.

---

## Strict Mode

* **Enforces sequential matching**. Arguments are matched in **order of schemas**.
* Spread arguments only collect **consecutive matching types**.
* Aliases and object property matching is supported.
* Missing required arguments produce **errors**.
* Optional arguments default to `undefined` if not provided.
* Designed for **API or function-level strictness**.

### Behavior

1. Checks if an argument is an object and contains a schema name or alias.
2. If `spread: true`, collects consecutive arguments matching the element type.
3. Otherwise, consumes the next matching argument in order.
4. Produces errors if a required argument is missing.

### Example

```js
import malle from "@briklab/malle";

function add(...args) {
  return malle({ mode: "strict" })
    .expect(
      { name: "mode", aliasNames: ["m"], type: "string", optional: true },
      { name: "numbers", type: "number[]", spread: true }
    )
    .guess(args);
}

add({ m: "sum" }, [1, 2, 3]);
// → { mode: "sum", numbers: [1, 2, 3], __DidSucceed: true, __errors: [] }
```

---

## Loose Mode

* **Flexible matching**: arguments can match schemas **out of order**.
* Spread arguments collect **any matching type, not necessarily consecutive**.
* Object properties and aliases are also supported.
* Missing required arguments generate errors, but other matches continue.
* Optional arguments default to `undefined`.

### Behavior

1. Scans all arguments for a matching object property or alias.
2. If not found, attempts to collect spread arguments of the correct type.
3. Falls back to first unmatched argument that satisfies the schema type.
4. Records missing required arguments as errors but does **not stop processing**.

### Example

```js
import malle from "@briklab/malle";

function add(...args) {
  return malle({ mode: "loose" })
    .expect(
      { name: "mode", aliasNames: ["m"], type: "string", optional: true },
      { name: "numbers", type: "number[]", spread: true }
    )
    .guess(args);
}

add([1, 2, 3], "sum");
// → { mode: "sum", numbers: [1, 2, 3], __DidSucceed: true, __errors: [] }
```

## Return Value

Both modes return an object:

```ts
{
  [schema.name]: any,   // mapped argument
  __DidSucceed: boolean, // true if no missing required arguments
  __errors: Array<{ name, expected, message }> // list of missing required arguments
}
```


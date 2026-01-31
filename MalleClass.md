


# MalleClass

Core class for argument parsing and runtime schema validation.

---

## Constructor

### `new MalleClass(config : Object)`

Constructs a new `MalleClass` instance.

#### Parameters

* `config.mode : string`
  Parsing mode. `"strict"` or `"loose"`. Default is `"strict"`.

* `config.debug : boolean`
  Enables debug logging. Default is `false`.

---

## Methods

### `.setDebug(value : boolean) : this`

Enables or disables debug mode.

#### Parameters

* `value : boolean` — `true` to enable debug, `false` to disable.

#### Returns

* `this` — chainable instance.

---

### `.setMode(mode : string) : this`

Sets the parsing mode.

#### Parameters

* `mode : string` — `"strict"` or `"loose"`.

#### Returns

* `this` — chainable instance.

---

### `.expect(...schemas : Object[]) : { guess : Function } | false`

Defines expected argument schemas and returns a `guess` function to map arguments.

#### Parameters

* `schemas : Object[]` — Array of schema objects. Each schema can contain:

  * `name : string` — Required name of the argument.
  * `type : string` — Expected type (e.g., `"string"`, `"number[]"`).
  * `optional : boolean` — Marks the argument as optional.
  * `spread : boolean` — Collects consecutive arguments.
  * `aliasNames : string[]` — Optional aliases for argument names.

#### Returns

* `guess : Function` — Function that maps runtime arguments to the schemas.
* `false` — If schema validation fails.

---

### `guess(...args : any[]) : Object`

Function returned by `.expect()`.

Maps runtime arguments to defined schemas according to the current parsing mode.

#### Parameters

* `args : any[]` — Runtime arguments.

#### Returns

* `Object` — Key-value map of schema names to argument values.

---

## Source

[package/core/class.js](https://github.com/EkaanshPC/malle/blob/main/package/core/class.js)





<h1><strong>Schema Documentation</strong></h1><p>Schemas define the <strong>expected structure of arguments</strong> for functions using <code inline="">.expect()</code>. Each schema object can include several fields that control how arguments are parsed.</p><hr><h2>Schema Object Fields</h2>

Field | Type | Default | Description
-- | -- | -- | --
name | string | required | The key for the argument in the returned object.
type | string | required | Expected type of the argument. Supports unions (e.g., `"string
optional | boolean | false | Marks the argument as optional. Missing optional arguments are set to undefined.
spread | boolean | false | Collects multiple consecutive (strict) or all (loose) matching arguments into an array. Auto-enabled if type ends with [].
aliasNames | string[] | [] | Alternate names for the argument, used when argument is an object containing keys.

<hr><h2>Rules and Behavior</h2><ul><li><p>If a schema object is <strong>invalid</strong> (missing required fields, wrong types, <code inline="">aliasNames</code> not array of strings), <code inline="">.expect()</code> will return <code inline="">false</code> and optionally log an error if <code inline="">debug: true</code>.</p></li><li><p>Optional fields (<code inline="">optional</code>, <code inline="">spread</code>, <code inline="">aliasNames</code>) are automatically normalized:</p><ul><li><p><code inline="">optional</code> → boolean</p></li><li><p><code inline="">spread</code> → boolean</p></li><li><p><code inline="">aliasNames</code> → array of strings</p></li></ul></li><li><p><strong>Spread detection</strong>: If <code inline="">type</code> ends with <code inline="">[]</code>, <code inline="">spread</code> is automatically set to <code inline="">true</code>.</p></li><li><p><strong>Debug mode</strong>: Logs validation errors and normalized schemas using <code inline="">cM.log</code> if <code inline="">debug: true</code>.</p></li></ul><hr><h3>Example</h3><pre><code class="language-js">import malle from "@briklab/malle";

malle()
  .expect(
    { name: "mode", aliasNames: ["m"], type: "string", optional: true },
    { name: "numbers", type: "number[]", spread: true }
  );
</code></pre><ul><li><p><code inline="">mode</code> → optional string, can also be referenced as <code inline="">m</code></p></li><li><p><code inline="">numbers</code> → collects all numeric arguments as an array</p></li></ul>
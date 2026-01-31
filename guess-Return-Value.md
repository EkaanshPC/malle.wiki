<h1><strong>guess() Return Value Documentation</strong></h1><p>The <code inline="">.guess()</code> function <strong>maps runtime arguments to the schemas</strong> defined via <code inline="">.expect()</code>.</p><hr><h2>Return Structure</h2><pre><code class="language-ts">{
  [schema.name]: any,        // matched argument or undefined if optional
  __DidSucceed: boolean,     // true if all required arguments were matched
  __errors: Array&lt;{          // errors for missing required arguments
    name: string,            // schema name
    expected: string,        // expected type
    message: string          // error message
  }&gt;
}
</code></pre><hr><h2>Behavior by Mode</h2><h3>Strict Mode</h3><ul><li><p>Arguments must match schemas <strong>in order</strong>.</p></li><li><p>Spread arguments only collect <strong>consecutive matching values</strong>.</p></li><li><p>Object and alias matching supported.</p></li><li><p>Missing required arguments produce errors and fail <code inline="">__DidSucceed</code>.</p></li></ul><h3>Loose Mode</h3><ul><li><p>Arguments can match schemas <strong>in any order</strong>.</p></li><li><p>Spread arguments collect <strong>all matching arguments</strong>, even non-consecutive.</p></li><li><p>Object and alias matching supported.</p></li><li><p>Missing required arguments are logged but other matches continue.</p></li><li><p><code inline="">__DidSucceed</code> will be <code inline="">false</code> if any required argument is missing.</p></li></ul><hr><h2>Example</h2><pre><code class="language-js">import malle from "@briklab/malle";

const result = malle({ debug: true })
  .expect(
    { name: "mode", aliasNames: ["m"], type: "string", optional: true },
    { name: "numbers", type: "number[]", spread: true }
  )
  .guess(["sum", 1, 2, 3]);

console.log(result);
/* → {
  mode: "sum",
  numbers: [1, 2, 3],
  __DidSucceed: true,
  __errors: []
} */
</code></pre><h3>Spread Example (Loose Mode)</h3><pre><code class="language-js">const result = malle({ mode: "loose" })
  .expect({ name: "nums", type: "number", spread: true })
  .guess(1, "a", 2, 3);

console.log(result);
/* → {
  nums: [1, 2, 3],
  __DidSucceed: false,
  __errors: [{ name: "nums", expected: "number", message: "missing required argument 'nums' (loose mode)" }]
} */
</code></pre><hr><h2>Notes</h2><ul><li><p><code inline="">.guess()</code> <strong>respects debug mode</strong>, logging step-by-step matching via <code inline="">cM.log</code>.</p></li><li><p>Always returns a <strong>normalized result object</strong>, whether or not all required arguments are present.</p></li><li><p>Supports <strong>optional arguments, spreads, alias names, union types, and both loose &amp; strict modes</strong>.</p></li></ul>
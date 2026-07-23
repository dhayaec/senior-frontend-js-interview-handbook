# Senior Frontend Engineer Interview Prep
### JavaScript Deep Dive — Questions, Follow-ups & Answers

---

## PART I — JavaScript Fundamentals

### 1. JavaScript Engine & Execution Context

**Q: Walk through how the JS engine executes a script — call stack, execution context, memory heap.**
A: The engine (e.g., V8) parses source into an AST, then compiles via an interpreter (Ignition) which produces bytecode, with hot paths optimized by a JIT compiler (TurboFan) into machine code. Execution happens on a single-threaded **call stack**: each function call pushes an **execution context** containing variable environment, lexical environment (scope chain), and `this` binding. Objects live on the **heap**; primitives and references live on the stack frame.

**Follow-up: What's inside an execution context?**
A: A Variable Environment (var/function declarations), a Lexical Environment (let/const, scope chain reference to outer environment), and the `this` binding — determined at call time, not definition time (except arrow functions).

**Follow-up: Global vs Function vs Eval execution context?**
A: Global context is created once (creates `window`/`global`, binds `this`); a new Function context is created per invocation; Eval context is rare/discouraged and runs in strict mode by default in modules.

**Follow-up: What is JIT compilation in V8's pipeline?**
A: Ignition interprets bytecode while collecting type feedback; if a function is called repeatedly with stable shapes, TurboFan compiles an optimized version. If assumptions break (e.g., a hidden class changes), V8 **deoptimizes** back to bytecode.

---

### 2. Scope, Hoisting & TDZ

**Q: Explain lexical scoping and hoisting for var/let/const/function.**
A: JS is lexically scoped — scope is determined by where code is written, not called. `var` and `function` declarations are hoisted and initialized (var → `undefined`, function → the function itself). `let`/`const` are hoisted but not initialized, living in the **Temporal Dead Zone (TDZ)** until their declaration line executes.

**Follow-up: Why does the TDZ exist?**
A: To catch bugs early — accessing a `let`/`const` before initialization throws a `ReferenceError` instead of silently returning `undefined` like `var` would, enforcing more predictable, fail-fast code.

**Follow-up: Classic TDZ gotcha?**
A:
```js
console.log(typeof x); // "undefined" (var, safe)
console.log(typeof y); // ReferenceError (let, TDZ)
var x = 1;
let y = 2;
```

---

### 3. Closures in Production

**Q: What is a closure and where do you use it in real apps?**
A: A closure is a function bundled with references to its lexical scope, allowing it to access outer variables after the outer function returns. Used for: private state (module pattern), memoization caches, event handler factories, debounce/throttle implementations, and React custom hooks (each render "closes over" that render's props/state).

**Follow-up: Classic closure bug in loops?**
A:
```js
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 0); // 3,3,3 — var is function-scoped
}
// fix: use let (block-scoped per iteration) or an IIFE
```

**Follow-up: Can closures cause memory leaks?**
A: Yes — if a closure retains a reference to a large object (e.g., a big DOM tree or dataset) and the closure itself is long-lived (an event listener never removed, a timer never cleared), that object can't be garbage collected.

---

### 4. `this` Explained

**Q: How is `this` determined in JavaScript?**
A: By the **call site**, following precedence: `new` binding > explicit binding (`call`/`apply`/`bind`) > implicit binding (`obj.method()`) > default binding (`undefined` in strict mode, global object otherwise). Arrow functions ignore all this and inherit `this` lexically from the enclosing scope.

**Follow-up: `this` inside a React class component method?**
A: Regular methods lose `this` when passed as callbacks (e.g., `onClick={this.handleClick}`) unless bound in the constructor, bound inline, or defined as class fields using arrow functions (`handleClick = () => {...}`), which auto-bind.

**Follow-up: `this` in a plain object method vs nested function?**
A: `obj.method()` binds `this` to `obj`, but a regular function *declared inside* that method loses that binding when called plainly — a common source of bugs before arrow functions became standard.

---

### 5. Call, Apply & Bind

**Q: Differences between call, apply, and bind?**
A: `call(thisArg, arg1, arg2...)` invokes immediately with individual args; `apply(thisArg, [args])` invokes immediately with an args array; `bind(thisArg, ...)` returns a new function with `this` (and optionally leading args) permanently bound, invoked later.

**Follow-up: Real use case?**
A: Method borrowing — `Array.prototype.slice.call(arguments)` to convert array-likes to real arrays (pre-spread era), or partial application: `const double = multiply.bind(null, 2)`.

**Follow-up: Polyfill for bind?**
A:
```js
Function.prototype.myBind = function(ctx, ...args) {
  const fn = this;
  return function(...rest) { return fn.apply(ctx, [...args, ...rest]); };
};
```

---

### 6. Arrow Functions

**Q: How do arrow functions differ from regular functions?**
A: No own `this`, `arguments`, `super`, or `new.target` — all inherited lexically. Cannot be used as constructors (`new` throws). No `prototype` property. Implicit return for single expressions.

**Follow-up: When should you avoid arrow functions?**
A: As object/class **methods** that need dynamic `this` (e.g., prototype methods relying on the calling object), and as constructors. Also avoid defining new arrow function callbacks inline in React render for props passed to memoized children — causes unnecessary re-renders.

**Follow-up: Do arrow functions have `arguments`?**
A: No — they inherit `arguments` from the enclosing scope; use rest params (`...args`) instead.

---

### 7. Prototypes & Inheritance

**Q: Explain the prototype chain.**
A: Every object has an internal `[[Prototype]]` link (exposed as `__proto__`), forming a chain that property lookups traverse until found or `null` is reached. `Function.prototype` is what instances created via `new Fn()` link to; `class` syntax is sugar over this same mechanism.

**Follow-up: `Object.create(null)` vs `{}`?**
A: `Object.create(null)` produces an object with **no** prototype — no inherited methods like `toString`, useful as a pure dictionary/map to avoid prototype pollution.

**Follow-up: Performance implications of deep prototype chains?**
A: Longer chains mean slower lookups for missing properties (engine must walk the whole chain) and can prevent V8 from optimizing via stable hidden classes/inline caches.

---

### 8. Objects vs Map vs WeakMap

**Q: When would you choose Map over a plain object?**
A: Map: any value (including objects) as keys, preserves insertion order reliably, `.size` property, better performance for frequent additions/deletions, directly iterable. Plain objects: JSON-serializable, simpler syntax, string/symbol keys only.

**Follow-up: Why WeakMap?**
A: Keys must be objects and are **weakly held** — if no other reference to the key exists, it's garbage collected along with its entry. Ideal for attaching private metadata to objects (e.g., DOM node → data) without causing memory leaks.

**Follow-up: Can you iterate a WeakMap?**
A: No — no `.size`, no iteration, no `keys()`. This is intentional: since entries can vanish at GC time non-deterministically, enumeration would be unreliable.

---

### 9. Arrays — Performance & Internals

**Q: How does V8 store arrays internally?**
A: V8 picks internal representations based on content: **PACKED_SMI** (small integers, contiguous), **PACKED_DOUBLE**, **PACKED_ELEMENTS** (mixed/objects), and their **HOLEY** counterparts if there are gaps. Holey/mixed-type arrays are slower since the engine can't make strong assumptions.

**Follow-up: push/pop vs shift/unshift performance?**
A: `push`/`pop` operate at the end — O(1) amortized. `shift`/`unshift` operate at the start — O(n), since every remaining element must be re-indexed.

**Follow-up: Why do sparse arrays hurt performance?**
A: `let a = []; a[100] = 1;` creates a holey array — V8 falls back to a slower dictionary-mode representation instead of a packed one, and array method iteration must check for holes.

---

### 10. Strings & Unicode

**Q: How are strings represented internally, and what pitfalls come from Unicode?**
A: JS strings are UTF-16 encoded and immutable. Characters outside the Basic Multilingual Plane (emoji, some CJK) are represented as **surrogate pairs** (2 UTF-16 code units), so `.length` and naive indexing can split a character in half.

**Follow-up: Example of the emoji length bug?**
A:
```js
"😀".length; // 2, not 1
[..."😀"].length; // 1 — spread uses the iterator protocol, code-point aware
```

**Follow-up: String interning / immutability implication?**
A: Since strings are immutable, every "modification" (concatenation, `.replace`) creates a new string; engines optimize repeated identical string literals via interning to save memory.

---

## PART II — Asynchronous JavaScript

### 11. Event Loop

**Q: Explain the event loop.**
A: JS runs on a single thread with a call stack. Async work (timers, I/O, DOM events) is handled by the runtime (browser APIs/libuv), which queues callbacks. The event loop continuously checks: is the call stack empty? If so, run all queued **microtasks**, then one **macrotask**, then repeat — interleaving rendering as needed.

**Follow-up: Browser vs Node event loop?**
A: Browsers run one microtask-drain per macrotask, synced to rendering. Node's loop (libuv) has explicit **phases** — timers, pending callbacks, poll, check (`setImmediate`), close callbacks — with `process.nextTick` and Promise microtasks draining between every phase.

**Follow-up: How does the loop interact with rendering?**
A: After microtasks drain, the browser may run a rendering step (style → layout → paint) if a frame is due, driven by `requestAnimationFrame` callbacks scheduled just before that step.

---

### 12. Microtasks vs Macrotasks

**Q: Difference and ordering?**
A: Microtasks (Promise `.then`, `queueMicrotask`, `MutationObserver`) run to **completion, fully draining the queue** before the next macrotask (`setTimeout`, `setInterval`, I/O, UI events) runs.

**Follow-up: Classic ordering question?**
A:
```js
console.log(1);
setTimeout(() => console.log(2), 0);
Promise.resolve().then(() => console.log(3));
console.log(4);
// Output: 1, 4, 3, 2
```

**Follow-up: Can microtasks starve the event loop?**
A: Yes — if a `.then` callback schedules another microtask recursively, macrotasks (including rendering and input) never get a chance to run, freezing the UI.

---

### 13. Promises Internals

**Q: What are the internal states of a Promise?**
A: `pending` → `fulfilled` or `settled` (`[[PromiseState]]`, `[[PromiseResult]]`). Once settled, state is immutable. `.then/.catch/.finally` register reactions that are scheduled as microtasks once the promise settles.

**Follow-up: How would you implement a minimal Promise?**
A: Track state + value, maintain callback queues for pending state, and when `resolve`/`reject` is called, flip state and flush queued callbacks asynchronously (via `queueMicrotask`) — this is the core of the Promises/A+ spec.

**Follow-up: Unhandled rejection handling?**
A: Listen for `window.onunhandledrejection` (browser) or `process.on('unhandledRejection')` (Node) to catch promises rejected with no `.catch` attached — important for production error monitoring.

---

### 14. Async/Await

**Q: How does async/await relate to Promises?**
A: Syntactic sugar — an `async function` always returns a Promise, and `await` pauses execution until the awaited promise settles, unwrapping the value or throwing the rejection, which can be caught with a normal `try/catch`.

**Follow-up: Sequential vs parallel await — common mistake?**
A:
```js
// Sequential (slow): each await blocks the next
const a = await fetchA(); const b = await fetchB();
// Parallel (fast): fire both, then await
const [a, b] = await Promise.all([fetchA(), fetchB()]);
```

**Follow-up: try/catch vs .catch — any difference?**
A: Functionally equivalent for a single await, but `try/catch` around multiple awaits catches errors from any of them in one block, while separate `.catch` per promise lets you handle each independently.

---

### 15. Fetch API

**Q: How does fetch differ from XHR, and what are its gotchas?**
A: Fetch is Promise-based, supports streaming response bodies, and has a cleaner API. Gotcha: fetch **only rejects on network failure** — a 404/500 still resolves successfully, so you must check `response.ok` manually.

**Follow-up: How do you implement a fetch timeout?**
A:
```js
const controller = new AbortController();
const id = setTimeout(() => controller.abort(), 5000);
fetch(url, { signal: controller.signal }).finally(() => clearTimeout(id));
```

**Follow-up: Fetch vs Axios?**
A: Axios auto-parses JSON, rejects on non-2xx by default, has built-in interceptors and request cancellation (via AbortController under the hood too) — convenient defaults fetch requires you to build yourself.

---

### 16. AbortController

**Q: How do you cancel an in-flight async operation?**
A: Create an `AbortController`, pass its `.signal` to `fetch` (or manually check `signal.aborted` in custom async code), and call `controller.abort()` to cancel — the fetch promise rejects with an `AbortError`.

**Follow-up: Cleanup pattern in a React `useEffect`?**
A:
```js
useEffect(() => {
  const controller = new AbortController();
  fetch(url, { signal: controller.signal }).then(setData).catch(e => {
    if (e.name !== 'AbortError') throw e;
  });
  return () => controller.abort(); // cancel on unmount/dep change
}, [url]);
```

**Follow-up: Aborting multiple requests at once?**
A: Share a single `AbortController` across all requests in a batch — calling `abort()` once cancels every fetch that was passed that same `signal`.

---

### 17. Debouncing & Throttling

**Q: Difference between debounce and throttle?**
A: **Debounce** delays execution until a pause in events (e.g., wait 300ms after the user stops typing). **Throttle** guarantees execution at most once per fixed interval regardless of event frequency (e.g., scroll handler firing every 100ms max).

**Follow-up: Leading vs trailing edge?**
A: Leading-edge debounce fires immediately on the first call then ignores subsequent calls until the wait elapses; trailing-edge (more common) fires only after the pause. Some implementations support both.

**Follow-up: Where would you use each?**
A: Debounce → search autocomplete input, form validation. Throttle → scroll/resize handlers, mouse-move drag tracking, analytics ping-on-scroll.

---

### 18. Race Conditions

**Q: What causes race conditions in async UI code and how do you prevent them?**
A: Out-of-order responses — e.g., a fast search query fired later returns before a slower earlier one, and the UI renders the stale result. Prevention: `AbortController` to cancel stale requests, or track a request ID/ignore flag and only apply the response matching the latest request.

**Follow-up: Stale closure bug in `useEffect` fetches?**
A: If a fetch's `.then` sets state without checking whether the component/effect is still "current," a response for an old prop value can overwrite newer state — guard with a `let ignore = false; return () => { ignore = true }` cleanup.

**Follow-up: AbortController vs ignore-flag pattern?**
A: AbortController actually cancels the network request (saves bandwidth); ignore-flag lets the request complete but discards the result — simpler but less efficient.

---

### 19. Promise Combinators

**Q: Differences between `all`, `allSettled`, `race`, `any`?**
A: `Promise.all` rejects fast on first rejection, resolves with all values otherwise. `allSettled` always resolves, giving `{status, value|reason}` per promise. `race` settles with whichever promise settles first (success or failure). `any` resolves on first **fulfillment**, rejecting only if all reject (`AggregateError`).

**Follow-up: When would you use `allSettled` over `all`?**
A: When you need results from independent requests regardless of individual failures — e.g., loading a dashboard with multiple widgets where one API failing shouldn't blank the whole page.

**Follow-up: `any` real use case?**
A: Fetching from multiple redundant CDN mirrors/endpoints and using whichever responds first successfully.

---

### 20. Web Workers

**Q: What are Web Workers and when do you use them?**
A: Background threads for CPU-heavy work (image processing, large data parsing/sorting) that would otherwise block the main thread and freeze the UI. They communicate via `postMessage`/`onmessage` using structured clone (or transferable objects for zero-copy transfer of buffers).

**Follow-up: Limitations?**
A: No DOM access, no access to most main-thread APIs like `window` — only a subset (fetch, IndexedDB, timers, message channels).

**Follow-up: SharedWorker vs dedicated Worker?**
A: A dedicated Worker is scoped to one script/tab; a SharedWorker can be accessed by multiple tabs/scripts from the same origin, useful for cross-tab state coordination.

---

## PART III — Memory & Performance

### 21. Garbage Collection

**Q: How does JS garbage collection work?**
A: Modern engines use a **generational, mark-and-sweep** collector. New objects go into a small "young generation" (Scavenger/minor GC, fast and frequent); objects surviving multiple collections get **promoted** to the "old generation," collected less often via a slower mark-sweep-compact (major GC).

**Follow-up: What triggers a major GC?**
A: When the old generation grows large enough to approach its heap limit, or under memory pressure — it's more expensive since it scans a much bigger object graph.

**Follow-up: How do you reduce GC pressure in hot paths?**
A: Avoid allocating new objects/closures inside tight loops or frequently-called render functions; reuse objects/object pools where possible; avoid unnecessary array spreading/cloning per iteration.

---

### 22. Memory Leaks

**Q: Common causes of memory leaks in JS/React apps?**
A: Uncleared `setInterval`/`setTimeout`, event listeners never removed, closures retaining large objects, detached DOM nodes still referenced from JS variables, and global variable accumulation (e.g., caches with no eviction).

**Follow-up: How do you detect leaks in Chrome DevTools?**
A: Take heap snapshots before/after an action repeated several times (e.g., mount/unmount a component 10x), compare retained size growth, and use the "Comparison" view to find objects that keep accumulating and their retainer paths.

**Follow-up: React-specific leak example?**
A: Subscribing to a WebSocket/event emitter in `useEffect` without returning a cleanup function that unsubscribes — each remount adds another listener.

---

### 23. WeakMap (Memory Use)

**Q: How does WeakMap help avoid leaks in caching/memoization?**
A: Using an object (e.g., a component instance or DOM node) as the key means the cached entry is automatically collected once that object has no other references — no manual cache-eviction logic needed.

**Follow-up: WeakRef and FinalizationRegistry?**
A: `WeakRef` holds a non-strong reference to an object so you can check if it still exists; `FinalizationRegistry` lets you register a cleanup callback to run after an object is GC'd — useful for advanced caching, but rarely needed and easy to misuse.

**Follow-up: Why must WeakMap keys be objects?**
A: Primitives are immutable and often interned/shared — there'd be no meaningful notion of "no other references" to trigger collection.

---

### 24. Rendering Performance

**Q: Describe the critical rendering pipeline.**
A: JavaScript → Style calculation → **Layout** (geometry) → **Paint** (pixels) → **Composite** (layers combined on GPU). Changing geometry-affecting properties (width, top) forces layout+paint+composite; changing `transform`/`opacity` can skip straight to composite.

**Follow-up: What causes layout thrashing?**
A: Interleaving DOM reads (`offsetHeight`) and writes (`style.width = ...`) in a loop forces the browser to synchronously recalculate layout repeatedly instead of batching — fix by batching all reads, then all writes.

**Follow-up: When should you use `will-change`?**
A: Sparingly, on elements about to be animated (promotes them to their own compositor layer ahead of time) — overusing it wastes GPU memory.

---

### 25. Browser Reflow/Repaint

**Q: Reflow vs repaint?**
A: **Reflow** (layout) recalculates element geometry/position and cascades to affected elements — expensive. **Repaint** just redraws pixels without geometry changes — cheaper. Compositing (transform/opacity) is cheapest since it skips both.

**Follow-up: How do you batch DOM operations to avoid thrashing?**
A: Read all needed layout values first, then perform all writes together (or use `requestAnimationFrame` / a library like FastDOM to schedule reads and writes in separate batches).

**Follow-up: Properties that trigger reflow vs repaint-only?**
A: Reflow: `width`, `height`, `top`, `left`, `font-size`, adding/removing DOM nodes. Repaint-only: `color`, `background-color`, `visibility`. Compositor-only: `transform`, `opacity`.

---

### 26. Event Delegation

**Q: What is event delegation and why use it?**
A: Attaching a single listener to a common ancestor instead of individual listeners on every child, relying on event **bubbling** — `event.target` identifies the actual clicked element. Reduces memory overhead and automatically covers dynamically-added children.

**Follow-up: Bubbling vs capturing?**
A: Capturing goes root→target, bubbling goes target→root (default phase for most listeners); `addEventListener(type, fn, true)` opts into capturing.

**Follow-up: How does React implement event delegation?**
A: React attaches most synthetic event listeners at the **root container** (not per-element), simulating bubbling through its own synthetic event system for consistency and performance across many elements.

---

### 27. Virtualization

**Q: How does list virtualization work (e.g., react-window)?**
A: Only the DOM nodes for currently-visible rows (plus a small overscan buffer) are rendered; a spacer div maintains total scrollable height, and rows are repositioned/recycled as the user scrolls — keeping DOM node count constant regardless of list size.

**Follow-up: Handling variable row heights?**
A: Requires measuring rows (via `ResizeObserver` or a cache built from a "measure on render" pass) and maintaining a position/offset cache instead of assuming a fixed row height.

**Follow-up: Accessibility concerns?**
A: Screen readers may not handle virtualized lists well since off-screen items don't exist in the DOM — mitigate with proper ARIA roles (`role="list"`, `aria-rowcount`) and ensure keyboard navigation still works across virtual boundaries.

---

### 28. Lazy Loading

**Q: How do you implement lazy loading in a React app?**
A: Route/component-level: `React.lazy(() => import('./Component'))` wrapped in `<Suspense>`. Image-level: native `loading="lazy"` attribute or an `IntersectionObserver` to load images as they approach the viewport.

**Follow-up: Route-based vs component-based splitting?**
A: Route-based splits at page boundaries (biggest win — users only download what they navigate to); component-based splits heavy, rarely-used widgets (modals, charts) within a page.

**Follow-up: IntersectionObserver-based lazy load, briefly?**
A: Observe a placeholder/img element; when it intersects the viewport (with a rootMargin buffer for pre-loading), swap in the real `src` and unobserve.

---

### 29. Caching

**Q: What caching layers exist in a frontend app?**
A: Browser HTTP cache (`Cache-Control`/`ETag` headers), Service Worker cache (Cache API, offline-capable), in-memory client cache (TanStack Query/SWR for server state), and application-level memoization.

**Follow-up: Cache invalidation strategy with TanStack Query?**
A: `staleTime` controls how long data is considered fresh; `queryClient.invalidateQueries` manually marks queries stale after mutations to trigger refetch; `staleWhileRevalidate` shows cached data immediately while refetching in background.

**Follow-up: ETags vs Cache-Control?**
A: `Cache-Control` sets freshness duration (`max-age`) avoiding a network round-trip entirely; `ETag` enables **revalidation** — a conditional request (`If-None-Match`) that returns 304 if unchanged, saving bandwidth but still requiring a request.

---

### 30. Profiling

**Q: How do you profile a slow React app?**
A: Chrome DevTools **Performance** tab to record and inspect the flame chart for long tasks (main-thread blocks >50ms) and layout/paint costs; React DevTools **Profiler** to see which components re-rendered and why (via "why did this render" flags/commit timings).

**Follow-up: What are Core Web Vitals and how do you measure them?**
A: **LCP** (largest contentful paint — loading), **INP** (interaction to next paint — responsiveness, replaced FID), **CLS** (cumulative layout shift — visual stability). Measured via `web-vitals` library, Chrome DevTools Lighthouse, or field data (CrUX/RUM).

**Follow-up: How do you identify unnecessary re-renders?**
A: React DevTools Profiler's "ranked" chart plus `why-did-you-render`, or manually checking prop/memo boundaries — often caused by new object/array/function literals created inline on every render passed to memoized children.

---

## PART IV — Advanced JavaScript

### 31. Modules

**Q: ESM vs CommonJS — key differences?**
A: ESM (`import`/`export`) is statically analyzable, asynchronous-capable, and exports **live bindings** (a reference, updates propagate). CommonJS (`require`/`module.exports`) is synchronous, dynamic, and exports a **copied value snapshot** at require time.

**Follow-up: Circular dependency handling?**
A: CJS returns whatever partial `module.exports` exists at the time of the circular require (may be incomplete); ESM's live bindings mean a circularly-imported value can still update correctly once fully evaluated, though execution order still matters.

**Follow-up: Dynamic `import()`?**
A: Returns a Promise, usable at runtime (not just top-level) — the mechanism behind code-splitting (`React.lazy`, route-based chunking).

---

### 32. Tree Shaking

**Q: How do bundlers eliminate dead code?**
A: Using ESM's static `import`/`export` structure, bundlers (Webpack/Rollup) build a dependency graph and can statically determine unused exports, removing them from the final bundle — this analysis isn't reliably possible with CommonJS's dynamic `require`.

**Follow-up: What breaks tree shaking?**
A: Side-effectful modules (code that runs on import, like polyfills or CSS imports) — bundlers conservatively keep them unless the library's `package.json` declares `"sideEffects": false` (or lists exact side-effect files).

**Follow-up: Why is barrel-file re-exporting (`index.js` re-exporting everything) sometimes bad for tree shaking?**
A: It can obscure which specific exports are actually used, causing bundlers to include more than necessary unless the bundler's analysis is sophisticated enough to trace through re-exports.

---

### 33. Generators

**Q: What are generator functions and their use cases?**
A: `function*` functions that can pause/resume execution via `yield`, returning an iterator. Used for lazy/infinite sequences, custom iteration logic, and (historically) async flow control via libraries like `co` before async/await existed.

**Follow-up: `yield*` delegation?**
A: Delegates iteration to another generator/iterable — `yield* otherGenerator()` — useful for composing generators.

**Follow-up: Practical modern use case?**
A: Implementing custom iterables (e.g., a tree/graph traversal that consumers can `for...of` over) or Redux-Saga's effect-based async orchestration.

---

### 34. Iterators

**Q: Explain the iterator protocol.**
A: An object is iterable if it implements `Symbol.iterator`, returning an iterator object with a `.next()` method returning `{value, done}`. `for...of`, spread, and destructuring all rely on this protocol.

**Follow-up: `for...of` vs `for...in`?**
A: `for...of` iterates **values** via the iterator protocol (arrays, strings, Maps, Sets — not plain objects unless they implement it); `for...in` iterates **enumerable property keys** including inherited ones, which is why it's discouraged for arrays.

**Follow-up: Custom iterable example?**
A:
```js
const range = {
  [Symbol.iterator]() {
    let i = 0;
    return { next: () => i < 3 ? { value: i++, done: false } : { value: undefined, done: true } };
  }
};
[...range]; // [0, 1, 2]
```

---

### 35. Symbols

**Q: What are Symbols used for?**
A: A primitive type guaranteeing uniqueness, used for collision-free object keys (avoiding accidental property overwrites), implementing well-known protocol hooks (`Symbol.iterator`, `Symbol.toPrimitive`, `Symbol.hasInstance`), and simulating semi-private properties.

**Follow-up: Are symbol properties enumerable?**
A: They're excluded from `for...in`, `Object.keys`, and `JSON.stringify`, but are still accessible via `Object.getOwnPropertySymbols` — not truly private, just "hidden from casual enumeration."

**Follow-up: `Symbol()` vs `Symbol.for()`?**
A: `Symbol()` always creates a new unique symbol; `Symbol.for(key)` uses a **global registry** — calling it with the same key returns the same symbol, useful for cross-realm/cross-module sharing.

---

### 36. Proxy

**Q: What does a Proxy do and where is it used?**
A: Wraps an object and intercepts fundamental operations (get, set, has, deleteProperty, etc.) via **traps**, enabling validation, logging, reactive state tracking, or virtual properties. Vue 3's reactivity system is built on Proxy.

**Follow-up: Performance overhead?**
A: Every trapped operation goes through an extra function call layer, so Proxies are slower than direct property access — fine for reactive framework internals, risky for extremely hot loops.

**Follow-up: Proxy vs `Object.defineProperty` (Vue 2 vs Vue 3)?**
A: `defineProperty` requires pre-defining getters/setters per known property (can't detect new property addition or array index changes without workarounds); Proxy intercepts *any* operation on the object, including dynamically added properties — why Vue 3 dropped Vue 2's limitation.

---

### 37. Reflect

**Q: What is the Reflect object for?**
A: A built-in object providing default implementations of the same operations Proxy traps intercept (`Reflect.get`, `Reflect.set`, etc.), meant to be used **inside** Proxy traps to forward the operation correctly, especially preserving `this`/receiver semantics.

**Follow-up: Why not just do direct property access inside a trap?**
A: Using `Reflect.get(target, prop, receiver)` correctly handles inherited getters/setters using the proxy itself as the receiver — direct `target[prop]` access can subtly break `this` binding in inherited accessor properties.

**Follow-up: Reflect vs Object methods generally?**
A: Reflect methods are designed as functions (not throwing on invalid input the way some `Object` methods do) and return booleans for success/failure (e.g., `Reflect.deleteProperty`), making them more predictable to use programmatically.

---

### 38. Descriptors

**Q: What are property descriptors?**
A: Metadata controlling a property's behavior: `value`, `writable`, `enumerable`, `configurable` (data descriptors), or `get`/`set` (accessor descriptors) — set via `Object.defineProperty`.

**Follow-up: How did Vue 2's reactivity use descriptors?**
A: It walked each data property and replaced it with a getter/setter pair via `Object.defineProperty`, so reads registered dependencies and writes triggered re-renders — the root cause of Vue 2's inability to detect new properties or array index sets.

**Follow-up: `Object.freeze` vs `Object.seal`?**
A: `freeze` makes properties non-writable and non-configurable (fully immutable, shallow); `seal` prevents adding/removing properties but existing ones remain writable.

---

### 39. Deep Clone

**Q: How do you deep clone an object in modern JS?**
A: `structuredClone(obj)` — a native, built-in deep clone supporting Dates, Maps, Sets, ArrayBuffers, and circular references. Older approaches: `JSON.parse(JSON.stringify(obj))` (loses functions, `undefined`, Dates become strings, breaks on circular refs) or `lodash.cloneDeep`.

**Follow-up: How does structuredClone handle circular references?**
A: It correctly preserves them, unlike `JSON.stringify` which throws on circular structures.

**Follow-up: What can't be cloned by structuredClone?**
A: Functions, DOM nodes, and class instances with prototype methods lose their prototype chain (only own enumerable data is copied) — for those, custom clone logic or a library is still needed.

---

### 40. Immutability

**Q: Why does immutability matter in React/Redux?**
A: React/Redux rely on **reference equality** checks (`===`) for cheap change detection (`shouldComponentUpdate`, `React.memo`, selector memoization). Mutating state in place keeps the same reference, so these checks fail to detect the change and skip necessary re-renders.

**Follow-up: How does Immer achieve immutable updates ergonomically?**
A: It uses Proxies to let you write "mutating" code against a draft object, then produces a new immutable object behind the scenes via **structural sharing** — unchanged parts of the tree keep their original references.

**Follow-up: Performance trade-off of deep immutable updates on large state trees?**
A: Structural sharing keeps updates efficient (only the changed path is copied, not the whole tree), but very frequent updates to deeply nested state can still cause overhead — a reason to keep normalized, shallow state shapes.

---

## PART V — System Design for Frontend

### 41. LRU Cache

**Q: Design and implement an LRU cache with O(1) get/put.**
A: JS `Map` preserves insertion order, so it can implement this directly: on `get`, delete and re-insert the key to mark it most-recently-used; on `put` at capacity, delete the first (oldest) key via `map.keys().next().value`.
```js
class LRUCache {
  constructor(cap) { this.cap = cap; this.map = new Map(); }
  get(key) {
    if (!this.map.has(key)) return -1;
    const val = this.map.get(key);
    this.map.delete(key); this.map.set(key, val);
    return val;
  }
  put(key, val) {
    if (this.map.has(key)) this.map.delete(key);
    else if (this.map.size >= this.cap) this.map.delete(this.map.keys().next().value);
    this.map.set(key, val);
  }
}
```

**Follow-up: Why not a doubly linked list + hash map (classic textbook answer)?**
A: That's the language-agnostic O(1) solution when no ordered map exists; in JS, `Map`'s guaranteed insertion order makes the linked-list bookkeeping unnecessary.

**Follow-up: LRU vs LFU?**
A: LRU evicts the least-recently-**accessed** item; LFU evicts the least-**frequently**-accessed item — LFU needs frequency counters and is more complex but better for workloads with stable "hot" items.

---

### 42. Pub/Sub

**Q: Implement a basic pub/sub system.**
A:
```js
class PubSub {
  #events = new Map();
  subscribe(event, cb) {
    if (!this.#events.has(event)) this.#events.set(event, new Set());
    this.#events.get(event).add(cb);
    return () => this.#events.get(event).delete(cb); // unsubscribe
  }
  publish(event, data) {
    this.#events.get(event)?.forEach(cb => cb(data));
  }
}
```

**Follow-up: Pub/sub vs Observer pattern?**
A: Observer is direct — subjects hold references to their observers. Pub/Sub adds a decoupling layer (an event/message broker) — publishers and subscribers never reference each other directly.

**Follow-up: How do you prevent memory leaks?**
A: Always return and use an unsubscribe function (as above), and call it in cleanup (e.g., `useEffect` return) — otherwise the Set retains callback closures indefinitely.

---

### 43. Event Bus

**Q: When would you use a global event bus in a frontend app vs Context/state management?**
A: For truly cross-cutting, loosely-coupled communication between unrelated components (e.g., a toast notification system, analytics events) where prop drilling or Context re-renders would be overkill. For actual shared UI state, Context/Zustand/Redux is more appropriate and traceable.

**Follow-up: Downsides of overusing an event bus?**
A: Makes data flow hard to trace/debug (implicit coupling, no clear source of truth), and easy to introduce leaks if listeners aren't cleaned up on unmount.

**Follow-up: Typed event bus in TypeScript?**
A: Use a mapped type for event name → payload type, so `bus.emit('userLoggedIn', payload)` is type-checked against a declared `EventMap` interface, catching mismatches at compile time.

---

### 44. State Management

**Q: How do you decide between local state, Context, Redux/Zustand, and TanStack Query?**
A: Local `useState` for component-only UI state. Context for low-frequency, broadly-needed values (theme, auth user) — not for high-frequency updates (causes re-render fan-out). Redux/Zustand for complex, cross-cutting **client** state with clear actions/history needs. TanStack Query for **server state** — data owned by the backend, needing caching, background refetch, and invalidation — a fundamentally different concern from client state.

**Follow-up: Why treat server state differently from client state?**
A: Server state is asynchronous, can go stale, and is shared across the app — trying to model it with plain Redux reducers means manually reimplementing caching, deduplication, and refetch logic that TanStack Query already solves.

**Follow-up: Zustand's core mechanism?**
A: A store holds state outside React, and components `subscribe` via a hook that re-renders only when the specific selected slice changes (shallow comparison) — avoiding the Context re-render-everything problem.

---

### 45. API Client

**Q: How would you design a reusable, typed API client?**
A: A thin wrapper around fetch/axios with: base URL + default headers, request/response **interceptors** (auth token injection, logging), centralized error normalization, and runtime response validation via Zod schemas so type safety extends beyond compile time into actual API responses.

**Follow-up: Handling token refresh on 401?**
A: An interceptor catches 401s, pauses/queues in-flight requests, fires a single refresh-token call, then retries the queued requests with the new token — must dedupe concurrent refresh attempts to avoid a refresh storm.

**Follow-up: Why validate responses with Zod even with TypeScript types?**
A: TypeScript types are erased at runtime and only reflect what you *assume* the API returns — Zod validates the actual runtime shape, catching backend contract drift before it causes silent bugs downstream.

---

### 46. Retry Mechanism

**Q: Implement retry with exponential backoff.**
A:
```js
async function retry(fn, { retries = 3, baseDelay = 300 } = {}) {
  for (let i = 0; i <= retries; i++) {
    try { return await fn(); }
    catch (err) {
      if (i === retries) throw err;
      const jitter = Math.random() * baseDelay;
      await new Promise(r => setTimeout(r, baseDelay * 2 ** i + jitter));
    }
  }
}
```

**Follow-up: Why add jitter?**
A: Without randomization, many clients retrying after the same failure (e.g., a brief server outage) all hit the server simultaneously at each backoff step — a "thundering herd." Jitter spreads retries out.

**Follow-up: Is it safe to retry POST requests?**
A: Only if the operation is **idempotent** (safe to repeat, e.g., has an idempotency key server-side) — otherwise a retried POST could create duplicate resources (double-submitted orders, etc.).

---

### 47. Rate Limiter

**Q: Implement a client-side token bucket rate limiter.**
A:
```js
class TokenBucket {
  constructor(capacity, refillPerSec) {
    this.capacity = this.tokens = capacity;
    this.refillPerSec = refillPerSec;
    this.last = Date.now();
  }
  take() {
    const now = Date.now();
    const elapsed = (now - this.last) / 1000;
    this.tokens = Math.min(this.capacity, this.tokens + elapsed * this.refillPerSec);
    this.last = now;
    if (this.tokens >= 1) { this.tokens -= 1; return true; }
    return false;
  }
}
```

**Follow-up: Rate limiter vs debounce/throttle?**
A: Debounce/throttle shape a **single stream** of UI events over time. A rate limiter enforces a hard cap on requests (e.g., "max 10 API calls/minute") often to respect a backend quota, regardless of how the calls are triggered.

**Follow-up: Client-side vs server-side rate limiting?**
A: Client-side is a courtesy/UX optimization (prevents obviously wasteful calls) but can't be trusted for security/abuse prevention — that must always be enforced server-side since client code can be bypassed.

---

### 48. Infinite Scroll

**Q: Design infinite scroll using IntersectionObserver.**
A: Render a sentinel element at the list's end; observe it with `IntersectionObserver`, and when it enters the viewport, fetch the next page (cursor-based) and append results. Combine with virtualization once the list grows large, to avoid unbounded DOM growth.

**Follow-up: Handling scroll position when prepending items (e.g., "load older messages" at top)?**
A: Before prepending, capture `scrollHeight`; after the DOM updates, adjust `scrollTop` by the delta in `scrollHeight` so the visible content doesn't visually jump.

**Follow-up: Cursor-based vs offset-based pagination?**
A: Offset (`page=3&limit=20`) breaks if items are inserted/deleted between requests (skipped/duplicated rows). Cursor-based (`after=<lastItemId>`) is stable against concurrent mutations and scales better on large datasets (no expensive `OFFSET` scans).

---

### 49. Search Autocomplete

**Q: Design a debounced, race-safe search autocomplete.**
A: Debounce keystrokes (~300ms), cancel the previous in-flight request via `AbortController` on each new keystroke, cache recent query results (Map keyed by query string) to skip redundant network calls, and only render a response if it matches the *current* input value.

**Follow-up: How do you keep it accessible?**
A: ARIA combobox pattern — `role="combobox"`, `aria-expanded`, `aria-activedescendant` for the highlighted option, and full arrow-key/Enter/Escape keyboard navigation, not just mouse selection.

**Follow-up: How would you cache across sessions vs just in-memory?**
A: In-memory Map/TanStack Query cache handles the session; for cross-session persistence (rare for search), you could layer in IndexedDB, though usually query results are considered too ephemeral to be worth persisting.

---

### 50. Offline-first Applications

**Q: How do you design an offline-first frontend app?**
A: Service Worker intercepts network requests and serves from **Cache API** (cache-first for static assets, network-first-with-fallback for API data); writes made offline are queued in IndexedDB and replayed via **Background Sync** once connectivity returns; UI applies **optimistic updates** immediately, reconciling with server confirmation later.

**Follow-up: How do you resolve conflicts from offline writes?**
A: Common strategies: last-write-wins (simplest, can lose data), server-side merge logic (e.g., CRDTs for collaborative apps), or surfacing a conflict to the user when both local and remote versions changed since the last sync.

**Follow-up: Cache-first vs network-first strategy — when to use each?**
A: Cache-first for versioned static assets (JS/CSS bundles, images) — speed matters more than freshness. Network-first (falling back to cache on failure) for API/data endpoints where freshness matters but offline availability is still desired.

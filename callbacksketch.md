## Callbacks (revised #743)

A guest exports one class per WebIDL callback function or callback interface, named after it. The guest is expected to use a type-erased closure type internally.

The guest constructs an imported callback resource by calling a static method with the same component name as the exported function.

On the import side:

interface callback {
  resource callback {
    event-listener: static func(rep: u64) -> callback;
  }
}

On the export side (`export callbacks: callbacks;`):

interface callbacks {
  resource event-listener {
    constructor(rep: u64);
    call: func(event: event);
  }
}

- `callback` calls the class constructor with `rep` and wraps the resulting guest resource object in a JS function. Calling that function invokes `call`, converting its arguments and result per `call`'s signature.
- Lifetime: the JS function owns the guest object, so the guest destructor runs through the guest resource FinalizationRegistry when the function is collected. Dropping the guest's `own<callback>` only drops the host handle. Cycles through guest state aren't collectible.
- Passing a `u64` rep instead of `own<r>` avoids the rule that an import can't mention an exported resource type. `u64` fits a pointer on memory64.
- Every WebIDL callback type in a signature becomes `borrow<callback>` or `own<callback>`, so callbacks are untyped on the import side.
- Single-operation callback interfaces (`EventListener`, `NodeFilter`) map the same way, since JS accepts a plain function for them.
- Unsupported, so members that use them are dropped: callback interfaces with more than one operation, `callback constructor`, and variadic callback arguments (`Function`). A class whose signature can't be lowered (for example `EventHandlerNonNull`, which returns `any`) also drops its users.
- `call` params and its result are lowered like results: the host converts JS arguments, so the guest gets `own` handles, and enums are `string`. Exported functions can't return `borrow` either.
- Identity holds for `removeEventListener`: the host resource value keeps the same JS function.
- The generator emits one exported class per WebIDL callback type that a kept member reaches, including through dictionary fields and other classes' signatures. Classes aren't merged by lowered signature, so class names stay stable across profiles. See [closure types](#closure-types).
- The generator records the expected class in a doc comment on each function or record with a `callback` (`` /// `callback` expects class `event-listener`. ``, `` /// Returns class `node-filter`. ``), so bindings can expose typed APIs like `add_event_listener(type, impl FnMut(Event))`. A JSON sidecar should replace this. Passing a class with the wrong signature isn't a trap: the JS function throws a `TypeError` at call time, when argument conversion fails.
- Events can be dispatched synchronously (`click()`, `dispatchEvent`), so `call` can reenter the guest during an import call. The JS-API allows this, but bindings must not hold borrows across import calls (e.g. a `RefCell` in Rust).
- To specify:
  - The `callback` brand check (`IsCallable`), so getters like `onclick` can return functions.
  - Behavior during the start function, before guest resource classes exist. Probably an error.

### Closure types

One class per callback type is enough in every mainstream guest language, because their closures are already type-erased, or can be with one box:

| Language | Erased closure | `rep` |
|---|---|---|
| Rust | `Box<dyn FnMut(Event)>` | thin pointer to the box (a fat pointer doesn't fit in `u64` on memory64), or a slab index |
| C++ | `std::function<void(Event)>` | pointer to it |
| C | function pointer + `void*` | pointer to a `{fn, data}` pair |
| Go, C#, Swift, Kotlin | native closures/delegates | handle into a GC-rooted table |
| Python, JS (in wasm) | any callable | handle into a table |

Cost per call:
- The JS-to-guest boundary dominates: argument lifting, plus a handle table insert and later drop for each `own` resource argument.
- Type erasure adds one indirect call (a vtable or `std::function` dispatch), which is negligible next to that.
- Monomorphizing would remove the indirect call, but it needs a WIT export per closure type. That means generating WIT from guest source, which normal bindgen flows don't do. Not worth it.

Cost per creation:
- One allocation for the closure state (zero for captureless closures).
- One allocation for the `rep` box or slab entry. Bindings could merge this with the exported resource's own rep allocation.
- The `callback` import call, which reenters the guest to run the exported constructor.
- A JS function plus a FinalizationRegistry registration.

Two downsides:
- Destruction is GC-driven, so closure state lives until the JS function is collected, even after `removeEventListener`.
- Creation makes a nested round trip into the guest. To avoid it, the guest could run `resource.new` itself and pass the handle index, with the builtin taking the handle out of the caller's table. That's faster, but it reaches into the guest's handle table. Probably not worth it unless creation shows up in profiles.


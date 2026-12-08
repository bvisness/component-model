# Web Preview 2 conventions

The "web preview 2" of the component model requires additional conventions that are too experimental to be part of the main component model spec for now. This document contains informal specifications of these conventions while they are iterated on.

## Callbacks

Callbacks are required for ergonomic bindings to many web APIs, e.g. `addEventListener` or `requestAnimationFrame`. The component model today lacks a true callback type. This document describes a convention for implementing callbacks on top of existing component model features, which can be used for web bindings in the interim before callbacks are supported natively.

In short, under this convention, callback functions are represented as resource types imported from the host. Constructing a callback actually constructs a corresponding exported resource type in the guest component, which has a `call` method. This allows callbacks to appear as parameters in imported functions, while allowing their implementation to be defined by the guest.

This import-calls-an-export behavior is an example of ["donut wrapping"](Explainer.md#virtualization-and-donut-wrapping) and can be represented entirely under existing component model semantics.


### The `wasm:js/callbacks` namespace

This convention defines a special `wasm:js/callbacks` namespace. A component can import resource types from `wasm:js/callbacks` using any names it chooses; each resource type is called a *callback*. For each imported callback, the guest must define its own resource type with a corresponding name, called a *callback impl*.

Callbacks and callback impls must both have constructors. Each callback impl must additionally have a method named `call`, which can have any signature. For each callback/impl pair, the constructors' parameters must precisely agree in names and types (because params will be forwarded from host to guest), but otherwise they can be anything. (Well, almost anything—see note below.)

To create a callback, the guest calls an imported callback constructor, e.g. `[construct]event-listener`. This constructor on the host then calls the _exported_ constructor of the same name on the guest, constructing the callback impl. The host then wraps the callback impl's `call` method in the callback and returns it to the guest. (On the web this will create a JS function; see "JS integration" below.)

Here is a complete example of this pattern. This component imports the web APIs `addEventListener` and `requestAnimationFrame`, and requests appropriate callbacks for each by importing `event-listener` and `frame-request-callback` types from `wasm:js/callback`. It also imports an unrelated `something-custom` callback to demonstrate that there is nothing special about the callback names. It then implements and exports all three corresponding callback impl resource types, which again have the same name as the callback imports. All three types have different constructor and call signatures.

```wasm
(component
  ;; Import callback resource types to be used by imported functions
  (import "wasm:js/callbacks" (instance $callbacks
    (export "event-listener" (type $a (sub resource)))
    (export "[constructor]event-listener" (func
      (param "func-ptr" u32)
      (result (own $a))
    ))

    (export "frame-request-callback" (type $b (sub resource)))
    (export "[constructor]frame-request-callback" (func
      ;; params not required
      (result (own $b))
    ))

    (export "something-custom" (type $c (sub resource)))
    (export "[constructor]something-custom" (func
      (param "func-ptr" u64) (param "closure-data-ptr" u64)
      (result (own $c))
    ))
  ))
  (alias export $callbacks "event-listener" (type $event-listener))
  (alias export $callbacks "frame-request-callback" (type $frame-request-callback))

  ;; Import web APIs and related types
  (import "wasm:js/global" (instance $global
    (export "add-event-listener" (func (param "type" string) (param "listener" (borrow $event-listener))))
    (export "request-animation-frame" (func (param "callback" (borrow $frame-request-callback))))

    (export "event" (type (sub resource)))
  ))
  (alias export $global "event" (type $event))

  ;; Main program, including callback implementations
  (core module $m (; ... ;))
  (core instance $i (instantiate $m))

  ;; Export callback impl resource types and their methods
  (type $a-impl-inner (resource (rep i32) (dtor (; ... ;))))
  (type $b-impl-inner (resource (rep i32)))
  (type $c-impl-inner (resource (rep i32) (dtor (; ... ;))))
  (export $a-impl "event-listener" (type $a-impl-inner))
  (export $b-impl "frame-request-callback" (type $b-impl-inner))
  (export $c-impl "something-custom" (type $c-impl-inner))

  (func (export "[constructor]event-listener") (param "func-ptr" u32) (result (own $a-impl))
    (canon lift (core func $i (; ... ;)))
  )
  (func (export "[method]event-listener.call") (param "self" (borrow $a-impl)) (param "event" (own $event))
    (canon lift (core func $i (; ... ;)))
  )

  (func (export "[constructor]frame-request-callback") (result (own $b-impl))
    (canon lift (core func $i (; ... ;)))
  )
  (func (export "[method]frame-request-callback.call") (param "self" (borrow $b-impl))
    (canon lift (core func $i (; ... ;)))
  )

  (func (export "[constructor]something-custom") (param "func-ptr" u64) (param "closure-data-ptr" u64) (result (own $c-impl))
    (canon lift (core func $i (; ... ;)))
  )
  (func (export "[method]something-custom.call") (param "self" (borrow $c-impl)) (result string)
    (canon lift (core func $i (; ... ;)) (memory (core memory $i (; ... ;))))
  )
)
```

Note that the callback constructors may have any number of params depending on the needs of the bindings generator. (It is nonetheless expected that in most cases there will just a single pointer-sized parameter, e.g. `(param $closure-ptr u32)`.)

Also note that the actual callback signature can be literally anything—in this convention, there is no validation that the final call method's function signature is what the imported function expects. For example, there is no component-level validation that a callback passed to `add-event-listener` takes `(own $event)` as a parameter. Any such validation must be performed at runtime by the host.

> [!NOTE]
> Although the parameters to a callback constructor could in principle be anything, it is unnecessary and largely unworkable to support constructor signatures that would require `memory` or `realloc`. Furthermore, since the `wasm:js/callbacks` instance exports no other types, defined types such as `record` and `variant` are not possible in parameters. Then there is the unpleasant possibility of a constructor taking a callback as a param...
>
> In light of such constraints, for simplicity, the only types that may appear as callback constructor parameters are primitives which flatten to a single value: `bool`, `s8`, `s16`, `s32`, `s64`, `u8`, `u16`, `u32`, `u64`, and `char`. There may be up to [`MAX_FLAT_PARAMS`](CanonicalABI.md#flattening) parameters in a callback constructor (although again the common case is expected to be just one).


### Performance characteristics

Although it cannot be statically known that callback functions will have the correct signature, a sufficiently advanced host (i.e. a browser) should still have enough information to make the actual callback fast. When the callback is registered, e.g. in the actual call to `addEventListener`, the host can inspect the signature of the callback and generate a specialized fast path. This fast path can then be taken when the callback is actually invoked.

It is expected that callback functions will be called much more frequently than the functions that register them. For example, when the user runs `addEventListener("mousemove", () => ...)`, the callback may well be run many thousands of times while `addEventListener` is run only once. Therefore we hope performance will be acceptable as long as the callback registration is reasonable and the callback itself is fast.

In the future, a proper callback type with function signature validation could close this gap and make `addEventListener` itself fast.


### JS integration

In JS, a *component callback* is a JS function with the following slots:
1. [[CallbackImpl]] - the guest resource object with a `call` method.
1. [[CallbackFunc]] - the JS version of the `call` method, captured at construction time.

A component callback holds a strong reference to its guest implementation via [[CallbackImpl]]. The impl's destructor will run via the impl's FinalizationRegistry when the component callback function is collected.

To `create a callback` given a guest resource object |impl|:
1. Let |callback| be a built-in function object with [[CallbackImpl]] and [[CallbackFunc]] slots whose behavior, given JS arguments |args|, performs:
    1. Return ? `Call`(|callback|.[[CallbackFunc]], |args|).
1. Set |callback|.[[CallbackImpl]] to |impl|.
1. Set |callback|.[[CallbackFunc]] to ! `Get`(|impl|, "call").
1. Return |callback|.

A *callback constructor* is a JS function with with the following slot:
1. [[CallbackImplClass]] - the constructor for the guest's corresponding impl resource type. May be empty during instantiation (e.g. while running a core start function).

To `create a callback constructor`:
1. Let |constructor| be a built-in function object with a [[CallbackImplClass]] slot.
1. Set |constructor|'s [[CallbackImplClass]] slot to **empty**.
1. Set |constructor|'s [[Call]] behaviour to throw a `TypeError`.
1. Set |constructor|'s [[Construct]] behavior, given JS arguments |args|, to perform:
    1. If |constructor|.[[CallbackImplClass]] is **empty**:
        1. Throw a RuntimeError.
    1. Let |impl| be the guest resource object ? `Construct`(|constructor|.[[CallbackImplClass]], |args|).
    1. Return `create a callback` given |impl|.

A JavaScript host need not have a pre-made component instance to supply for a `wasm:js/callbacks` import; indeed it cannot, as the names of the callbacks are supplied by the guest. Instead, imports from the `wasm:js/callbacks` instance work like so during the `read the instance import` step:

1. If the guest imports any resource type with name |name|:
    1. Let |constructorName| be the string-concatenation of "[constructor]" and |name|.
    1. Let |callName| be the string-concatenation of "[method]", |name|, and ".call".
    1. If the guest does not export a resource type with name |name|:
        1. Throw a TypeError.
    1. If the guest does not export a function with name |constructorName|:
        1. Throw a TypeError.
    1. If the guest does not export a function with name |callName|:
        1. Throw a TypeError.
    1. Let |constructor| be `create a callback constructor`.
    1. Let |r| be a new *host resource type* with constructor |constructor| and no destructor.
    1. Return |r| to the guest.
1. If the guest imports any constructor with name |name| and signature |hostSignature|:
    1. Let |r| be the constructor's host resource type (which exists due to validation).
    1. If |hostSignature| has invalid parameters (per the note above):
        1. Throw a TypeError.
    1. Let |guestConstructor| be the guest's exported constructor of name |name|, and let |guestSignature| be its signature.
    1. If the parameters of |hostSignature| and |guestSignature| are not identical:
        1. Throw a TypeError.
    1. Return |r|'s [[ConstructorObject]].

Then later in `instantiate a component`, after `create the exports object`:

1. For each host resource type |r| that was imported from `wasm:js/callbacks`:
    1. Let |callbackConstructor| be |r|.[[ConstructorObject]].
    1. Let |exportsObject| be the guest's exports object.
    1. Let |implClass| be the *guest resource class* in |exportsObject| corresponding to |r|.
    1. Set |callbackConstructor|'s [[CallbackImplClass]] slot to |implClass|.

TODO: Full reference in JS-Reference.md
TODO: Don't get |call| from the prototype, probably get the underlying component function directly somehow
TODO: What thisValue do we have for the guest callback function? Does it matter if we go straight to the component function?

# Component model callbacks in Web Preview 2

Suppose we need to import the web's `addEventListener` function:

```
(import "add-event-listener" (func (param "type" string) (param "listener" ???)))
```

We need to construct some kind of callback to pass to this. But the component model doesn't allow you to pass functions as parameters; allowing functions to flow as parameters into other components would rapidly lead to violations of component model invariants.

In the future we expect the component model to have a dedicated callback type that is restrictive enough to avoid the problems of general-purpose function values. But in the meantime we have to invent a solution ourselves.

Our current sketch is to shove the callback inside a resource type. Inside a component (the "guest"), we can set up a resource type with a `call` method that has whatever signature we so desire:

```
(export "my-callback" (type (resource (rep i32))))
(export "[method]my-callback.call" (func (param "event" event)))
```

The problem here is that this resource type is defined inside the guest. So how can it appear as a parameter in the guest's imports? Yet we can't import this resource type because the `call` method clearly must be defined in the guest.

Let's explore from the other direction. We want to import a resource type to use as a parameter, e.g. `(param "listener" (borrow $CB))`. We need not import a `call` method because we have no need to actually call the callback ourselves; the "host" (the browser) will call it. So the import could be as simple as:

```
(import "callback" (type (sub resource)))
```

But how do we actually create a callback? We need to call a function, defined by the host, that actually constructs `my-callback`. It can't actually reference the `my-callback` type directly, but what if we didn't have to? We can do a little trick by lining up the import and export names:

```
(import "callbacks" (type (instance
  (export "callback" (type $cb (sub resource)))
  (export "[static]callback.my-callback" (func (param "func-rep" u64) (result (own $cb))))
)))
(import "add-event-listener" (func (param "type" string) (param "listener" (borrow $cb))))

(export "my-callback" (type $my-callback (resource (rep i32))))
(export "[constructor]my-callback" (func (param "func-rep" u64) (result (own $my-callback))))
(export "[method]my-callback.call" (func (param "self" (borrow $my-callback)) (param "event" (borrow $event))))
```

To create a callback now, we can perform the following process:

- The guest calls the imported `[static]callback.my-callback`, passing a function pointer (or other meaningful index/ID).
- The host extracts `my-callback` from the function name and calls `[constructor]my-callback` with the function pointer, getting `(own $my-callback)`.
- The host wraps the `my-callback` in a `callback` and returns it to the guest.

The resulting `callback` is type-erased, in that nothing is known about its underlying signature, but the host hangs onto the necessary information behind the scenes. When the guest now calls `add-event-listener`, the host can set up the callback as necessary and ensure that `[method]my-callback.call` gets called on the correct `my-callback` object.

This approach is quite general and doesn't require any magic host powers. It also allows the guest to declare as many callback signatures as it wants with as many different names as it wants; as long as the host gets objects with a `call` method, that works.

A proper callback type would still be beneficial, as this scheme presents no opportunity for validation of function types. Callback signature mismatches can only manifest as runtime errors. However, most such problems can be prevented using static types in bindings, and runtime type checks can still be performed at the point where the callback is registered, before the callback is called. This means that, although types are somewhat erased, a sufficiently advanced host would still have the required type information to ensure that the actual callback call is fast.


## Implementation

| Language | `func-rep` | Bindings convention |
| C | function pointer (or pointer to box) | 

### C

```c
#include <stdio.h>
#include <stdlib.h>

#include "wit.h"

// ============================================================================
// my-listener resource type implementation

// Backing data for my-listener
typedef void (*my_listener_func_t)(exports_ls_my_listener_t *self,
                                   exports_ls_own_event_t event);
struct exports_ls_my_listener_t {
  my_listener_func_t func;
  // Any closure data could go here too.
};

// [constructor]my-listener implementation. The func_rep is actually an
// exports_ls_my_listener_t* that we passed to [static]callback.my-listener.
exports_ls_own_my_listener_t
exports_ls_constructor_my_listener(uint64_t func_rep) {
  return exports_ls_my_listener_new((exports_ls_my_listener_t *)func_rep);
}

// my-listener destructor implementation
void exports_ls_my_listener_destructor(exports_ls_my_listener_t *box) {
  free(box);
}

// [method]my-listener.call implementation
void exports_ls_method_my_listener_call(exports_ls_borrow_my_listener_t self,
                                        exports_ls_own_event_t event) {
  self->func(self, event);
  cb_event_drop_own(event);
}

// ============================================================================
// Main user program

// Actual callback functions matching our my_listener_func_t typedef
void on_click(exports_ls_my_listener_t *self, exports_ls_own_event_t event) {
  printf("Click!\n");
}
void on_keydown(exports_ls_my_listener_t *self, exports_ls_own_event_t event) {
  printf("Key pressed!\n");
}

int main() {
  wit_string_t click_type;
  wit_string_t keydown_type;
  wit_string_set(&click_type, "click");
  wit_string_set(&keydown_type, "keydown");

  exports_ls_my_listener_t *listener_click =
      malloc(sizeof(exports_ls_my_listener_t));
  exports_ls_my_listener_t *listener_keydown =
      malloc(sizeof(exports_ls_my_listener_t));
  *listener_click = (exports_ls_my_listener_t){
      .func = on_click,
  };
  *listener_keydown = (exports_ls_my_listener_t){
      .func = on_keydown,
  };

  cb_own_callback_t cb_click =
      cb_static_callback_my_listener((uint64_t)&listener_click);
  cb_own_callback_t cb_keydown =
      cb_static_callback_my_listener((uint64_t)&listener_keydown);

  wit_add_event_listener(&click_type, cb_click);
  wit_add_event_listener(&keydown_type, cb_keydown);
}
```

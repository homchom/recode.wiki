Whether you are a skilled programmer, or you just play DiamondFire sometimes, you are probably familiar with *events*, defined things that happen with attached code. recode makes use of these extensively, but we refer to them in two groups: **events** and **detectors**.

### From DiamondFire to Software Development

On DiamondFire, each event can only be placed once per plot, and any code that should run on that event is placed after it. However, in most other contexts, events can and should be found multiple times. To be more precise, events have one or more **listeners**; listeners are where code is added. In that sense, "event" blocks on DiamondFire are actually singular *event listeners*. The event itself (for example, a player taking damage) then notifies each listener to run its associated code.

### Events in Practice

Here is an example of how recode uses events; the code below is a snippet taken from the "Sign Render Distance" feature.

```kt
val FSignRenderDistance = feature("Sign Render Distance") { module ->
    module.onEnable {
        RenderBlockEntitiesEvent.listenEach { context ->
            for (element in context) {
                val blockEntity = element.value
                if (blockEntity is SignBlockEntity) { // ... }
            }
        }
    }
    module
}
```

In this example, `RenderBlockEntitiesEvent` is an event, and the lambda expression passed to `listenEach` is a listener. When the event is run with `RenderBlockEntitiesEvent.run()`, the listener code (starting with `for (element in context)` runs with it. What makes these events (and specifically event listeners) so useful for recode is it allows us to group together code by *what* feature they are a part of, not *how* they are implemented.

## Events: Custom and Wrapped

Syntactically, what separates *events* from *detectors* is that events are run **explicitly**, whereas detectors are run **algorithmically**. We will start with just events for now.

### Declaring a `CustomEvent`

Because events are run explicitly, actually declaring them is simple. You just need to specify what type of *context* the event provides, and what type of *result* it will return.
- Event context can be thought of as a type of function parameters, or continuing with the DiamondFire analogy, the "Event Values" category of Game Values. However, because of how type parameters work in Java/Kotlin, we instead define one "context type" that contains all of the parameters.
- The event result is what is returned by the event, specifically the `CustomEvent::run` function.

The simplest way to create an event is the `createEvent` function, which returns a `CustomEvent`. It takes one parameter, [`resultCapture: (T) -> R`](https://kotlinlang.org/docs/lambdas.html) which generates the event's result from the event's context. Other variants of `CustomEvent` exist, such as `SimpleValidatedEvent`, which is explained later. What makes event context types especially powerful is that they can be mutable, meaning that event listeners can modify the context in order (However, such cases should be [thread-safe](https://kotlinlang.org/docs/shared-mutable-state-and-concurrency.html)).

It's probably easiest to learn by example from here. Let's start with a simple one.

```kt
object ReceiveGamePacketEvent :
    CustomEvent<Packet<*>, Unit> by createEvent()
```

- The *context type* of `ReceiveGamePacketEvent` is `Packet<*>`, because the only information passed to listeners is what packet was received.
- The *return type* is `Unit`, which in Kotlin means it is meaningless and can be ignored. When the return type is `Unit`, the overload `createEvent()` with no parameters exists which does what you'd expect.

Another example:

```kt
object PlaySoundEvent :
    SimpleValidatedEvent<ClientboundSoundPacket> by createValidatedEvent()
```

This event is [delegated](https://kotlinlang.org/docs/delegation.html) to the event returned by `createValidatedEvent()`, which is defined below:

```kt
fun <T> createValidatedEvent() = createEvent<SimpleValidated<T>, Boolean> { it.isValid }
```

So we can see that `PlaySoundEvent` has the context type `SimpleValidated<ClientboundSoundPacket>` and the result type `Boolean`, where the result represents whether or not the event is "valid" or should be cancelled. (This is called a **validated event**. `SimpleValidated` is a mutable class with functions `validate` and `invalidate`.)

### Implementing a `CustomEvent`

### Wrapping Fabric Events

## Detectors and Requesters
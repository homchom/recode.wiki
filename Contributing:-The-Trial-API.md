As explained in the section on [detectors](https://github.com/homchom/recode/wiki/Contributing:-Events-and-Detectors#detectors-and-requesters), **trials** are the backbone of writing events that are based on other events. This supplemental page explains what trials are, why they are, and how they can be written effectively.

### Understanding Trials

Consider the "auto /tip" feature. If you were coding it from scratch, how would you detect active boosters on server joins?

If a booster is active when a player joins DiamondFire, a message is sent saying who activated the booster, what amplifier it is, and how long it lasts. If you haven't tipped that player, it also tells you to `/tip` them for a token notch. So maybe we could just listen to `ReceiveChatMessageEvent` for each variation of the message and run `/tip`—except we can't, because the "message" is actually three messages.

One solution would be to manage a counter variable and listen for it like that, except you'd also need to be cognizant of the fact that the `/tip` message is optional, so it might only be two messages. Then the result needs to be accessible somehow by the code for when a player joins DiamondFire, so you'd need to wrap it with a `CustomEvent`. There are edge cases beyond this, too: for example, what if the mod sends a `/tokens` request and is expecting a message back? A simple event would yield the first message received to both detectors, and the second one would be stray. If the detectors support message hiding, then there'd be an unexpected message in chat.

The Trial API is not the objective solution, but it was developed as a way to unify and solve these problems. It also doesn't make trivial the hard task of working against the DiamondFire plugin, but it makes it more pleasurable and standardized. With that said, let's take a look at the actual API.

```kt
object JoinDFDetector :
    Detector<Unit, JoinDFInfo> by detector("DF join",
        trial(JoinServerEvent, Unit) { _, _ ->
            requireFalse(isOnDF) // if already on DF, this is a node switch and should not be tested
            requireTrue(mc.currentServer.ipMatchesDF)

            val messages = ReceiveChatMessageEvent.add()
            val tipMessage = ActiveBoosterInfo.detect(null).map(::Case).addOptional()

            val disconnect = DisconnectFromServerEvent.add()
            suspending {
                failOn(disconnect)

                val patch = +test(messages, unlimited) { (text) ->
                    patchRegex.matchEntireUnstyled(text)?.groupValues?.get(1)
                }

                val locateMessage = StateMessages.Locate.request(mc.player!!.username, true)

                val canTip = tipMessage.any { (message) -> message?.canTip ?: false }
                JoinDFInfo(locateMessage.state.node, patch, canTip)
            }
        })
```

There's a lot going on here, so let's unpack it one at a time.

## Creating a Trial

Detectors must have one or more trials, and these are created with the `trial` function. Each trial receives at least three parameters:

1. The *basis* is the event that starts the trial. For example, `DFStateDetectors.EnterSpawn` has two trials, one with the basis `JoinDFDetector` and one with the basis `teleportEvent` (a local variable filter of `ReceiveGamePacketEvent`).
2. Trials are passed input variables from the detectors they're contained in when `detect` or `request` is called explicitly, but otherwise there needs to be a *defaultInput* for the trial.
3. The magic happens in the *tests* parameter. This is the logic that actually runs the trial and determines whether it is a success or a failure.

In the example of `JoinDFDetector` above, `basis == JoinServerEvent` and `defaultInput == Unit`.

## `TrialScope`

TODO

## Writing Good Trials

TODO
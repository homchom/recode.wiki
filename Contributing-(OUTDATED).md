# This page is currently outdated. We are working on a new set of contribution pages.

recode is an open-source mod, so anyone in the DiamondFire community is welcome (and encouraged!) to help with the project. However, there are a few pieces of information you should be aware of, and a few guidelines you should follow. This page lists them in detail, but don't be intimidated or afraid to contribute! Even if you're a beginner, we're happy to help.

(This page is a work-in-progress and will be improved over time as feedback is gathered.)

### TL;DR
1. Post a suggestion or issue report before contributing.
2. Know how to work with the mod's codebase, especially the feature and module system.
3. Write safe and clean code, preferring Kotlin to Java.
4. Create one pull request per feature/fix and one branch per pull request.

## Basic Guidelines

### Open-source Etiquette

Since many of you reading this perhaps have never contributed to an open-source project before, it is important to note that **open-source does not mean that anyone can add anything they want to the mod.** It still has a project lead (homchom), a developer team who make decisions, etc. While contributing code to the project yourself can be a great way to help features get added (and added the way you want them to be added), you don't want to simply contribute everything and anything at your discretion, as that just makes things harder for everyone, yourself included.

### The Contribution Process

The general process for contributing is as follows:

1. Find something you want to add or fix, if you don't have one already. Our [Discord](https://discord.gg/GWxWtcwA2C), the [Issues](https://github.com/homchom/recode/issues) tab on GitHub, and the [roadmap](https://github.com/homchom/recode/wiki/Roadmap) are all good places to look.
2. If it's anything more than a very minor addition or simple bugfix, start by finding or creating a suggestion or issue report (don't create one if it already exists!). This can be done on our Discord or via the Issues tab. If there is anything you need to know before proceeding, a developer and/or contributor will tell you there.
3. If you don't have one already, create a fork of the repository to make your code changes on, then create a new branch to make your changes on. If you are not comfortable with using Git or GitHub, see [below](https://github.com/homchom/recode/wiki/Contributing-to-recode#working-with-git).
4. Once ready, submit your changes for approval by creating a [pull request](https://github.com/homchom/recode/pulls) (PR). Developers and contributors may comment on your PR requesting changes.

## Navigating the Codebase

Knowing how the mod's code is structured is essential to making any changes to the mod. There is generally an intended way everything should be added (although many of these are not yet finished, as the mod is in beta).

### Features and Modules

Each self-contained group of code that adds user functionality to the mod is called a **feature**, and can be created by using the `feature {}` function and assigning its result to a top-level variable. See [`CodeSearch.kt`](https://github.com/homchom/recode/blob/main/src/main/java/io/github/homchom/recode/feature/rendering/CodeSearch.kt) for an example. Many features from CodeUtilities 2 have not yet been ported over to the new feature system.

Features are a specific type of **module**, but modules make up non-features too, such as internal systems (see [`CustomOutlineProcessor.kt`](https://github.com/homchom/recode/blob/main/src/main/java/io/github/homchom/recode/render/CustomOutlineProcessor.kt) for an example). Modules have **children** (dependencies) and **parents** (modules that depend on it). All modules are either **weak**, meaning they are loaded and unloaded by the mod as needed based on its parents, or **strong**, meaning they remain active even if all parents are inactive.

### Events

Events are recode's version of [Fabric events](https://fabricmc.net/wiki/tutorial:events), and are used for running code when something significant happens and/or affecting what happens. They work very similarly, but are streamlined and have more functionality. Unlike DiamondFire code, where all code is added to one event, **an event can and should have a unique listener per module or feature**. This way, unrelated code is separated in the codebase, and event listeners can be enabled and disabled with the modules that create them.

Recode events are run with the `run()` function; when this happens, all listeners (added with `listen()` and `hook()`) are run in order. Events are run with **context** and a **result**; the context is like a group of parameters provided by the event, and the result is a mutable object that the event uses after completion. See [`MBlockEntityRenderDispatcher.java`](https://github.com/homchom/recode/blob/main/src/main/java/io/github/homchom/recode/mixin/render/MBlockEntityRenderDispatcher.java) for an example of how events are run and `CodeSearch.kt` for an example of how they are listened to.

Note that **recode events should always be used over regular Fabric events**. If using a Fabric event from another mod (such as the Fabric API), and a recode event corresponding to it does not already exist, wrap it into a recode event using the `wrapEvent()` function; see [`RenderEvents.kt`](https://github.com/homchom/recode/blob/main/src/main/java/io/github/homchom/recode/render/RenderEvents.kt) for an example.

### Feature or No Feature?

Eventually, all new features should be created with the `feature {}` function described above. However, the mod is still in beta, and features are limited in functionality. So, when working with many older parts of the mod (such as adding new commands), you will still not use them for now. In general, features and modules should currently only be used for functionality that comes from listening to events.

Unmigrated systems like commands, etc are not yet documented here; for now, if you want to add a command, look at how other commands are defined and try to copy what they do.

### Mixins

[Mixins](https://fabricmc.net/wiki/tutorial:mixin_introduction) are a powerful tool used by Fabric to modify Minecraft's source code. However, they are unsafe and hard to use properly, so in general they should be avoided unless mixins are the only way to achieve what you want. For example, events (see above) are often a sufficient alternative; the [Fabric API](https://github.com/FabricMC/fabric) has many helpful predefined events so you don't have to create a mixin yourself (remember to wrap it into a recode event!).

## Code and Style Guidelines

### Safety and Convention

Writing safe and clean code is important to ensure that the code you write is (mostly) bug-free, doesn't cause unintended effects, and can be easily read and changed by others. By "safe" code I mean code that follows statically typed coding practices, and by "clean" code I mean code that follows Java and Kotlin [coding conventions](https://kotlinlang.org/docs/coding-conventions.html) within reason and isn't over-complicated or over-engineered.

1. Avoid reliance on runtime errors as much as possible, as those lead to crashes. Prefer static typing and compile errors, but when necessary, try/catch your code properly. **Don't just catch all exceptions and print the stack trace.**
2. Write abstract and polymorphic code when appropriate. Prefer interfaces to open inheritance (`sealed` classes and `private open` classes are fine).
3. Don't work with threads directly. Use the [kotlinx.coroutines](https://kotlinlang.org/docs/coroutines-overview.html) library when concurrent or parallel code is needed. Note that this is a pretty complicated library, as asynchronous code is hard to write safely in general, so if you don't feel comfortable with this, let someone else do it instead.

### Kotlin

As the mod is gradually migrating to Kotlin, **prefer writing Kotlin over Java for new files**. When modifying old files written in Java, you can of course keep them in Java. If you do not know the Kotlin language, you will want to familiarize yourself by reading its [documentation](https://kotlinlang.org/docs/getting-started.html). (Don't worry - the basics are extremely simple if you know Java! You'll be glad you learned it.) Note that **mixins are still written exclusively in Java.**

You will want to especially be familiar with the following concepts, as recode uses them extensively:

1. [Extensions](https://kotlinlang.org/docs/extensions.html)
2. [Kotlin lambdas and `inline` functions](https://kotlinlang.org/docs/inline-functions.html)
3. [`sealed` types and `object`s](https://kotlinlang.org/docs/object-declarations.html)
4. [The `by` keyword](https://kotlinlang.org/docs/delegation.html)
5. [Scope functions](https://kotlinlang.org/docs/scope-functions.html)

## Working with Git

Git is what we use to track and manage changes to the code by different people. This page is not a Git tutorial, but because it is so easy to mess up while using, and fixing issues with Git can be a massive pain, I wanted to put some basic tips here and address some common pitfalls.

1. **Create one pull request per feature or fix.** We don't want unrelated changes in the same pull request because that makes it much harder to approve, deny, or comment/request changes on individual features or groups of code. Changes/fixes can share a pull request if they are very related.
2. **Always create a new branch before starting something new.** This is because pull requests are created from branches, not specific changes. If you create a pull request from a branch and then make new changes on that branch, those new changes are automatically applied to the pull request as well, and as mentioned above we don't want unrelated changes and fixes in the same pull request.
3. **Be careful with rebase.** Git provides two options when combining your local changes and changes from a repository: merge and rebase. If there are no merge conflicts, meaning the two sets of changes can be safely combined without issue, then these two are the same. But when there *are* conflicts, it is important to be careful with rebase. If you are unsure, just stick to merge, but if you are going to rebase, **ONLY do so if you have not pushed anything since**. This is because rebase rewrites commit history to make your local changes the newest, rather than introducing additional merge commits. This leads to a cleaner Git tree but **overwrites commit history**, so using it with already public commits is an absolute no-no.

## Conclusion
Thanks for reading! You can ask for help with any of this in our Discord server at any time. Additionally, once you have contributed at least once, you are eligible for the server's Contributor role, which has a chat of its own where you can work more closely with other contributors.
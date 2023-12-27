When adding features to a client-side mod like recode, **mixins** are inevitable. Unfortunately, they are also quite complicated. Mixin is an established library and they have [their own wiki](https://github.com/SpongePowered/Mixin/wiki), but it is written for the technically savvy. So, while this wiki page is not strictly necessary, it is designed to be a more practical introduction to mixins for people who don't care about the ultra-fine details.

## Understanding Mixins

With that said, some details are more important than others. So before writing our first mixin, I want to address some things.

### Why Mods Need Mixins

Minecraft mods are fundamentally different from other types of coding projects, and I think this is often underappreciated. Software development as a discipline is one where robustness and safety is respected and often prioritized. As such, it is important to structure our projects in a way that we are not left to resort to "hacky" solutions to problems; those can be recipes for disaster. But we didn't make Minecraft! It is an independently developed game, made by Mojang Studios. While they allow Java Edition to be modded, it doesn't have an official modding API, and the community is left to their own devices. For example, a mod by itself can't *change* Minecraft's code when it needs to: it can only *add* to it. How else would recode make signs glow for features like Code Search? This is where mixins come in.

### What Mixin Actually Is

Changing code that we didn't write is actually very hard. If you're familiar with binary compatibility and the Java Virtual Machine, then you should know why this is, but that is beyond the scope of this wiki. What matters is, such a task is hard for two reasons:

1. **The code can change at any time.** For example, we don't want to change Minecraft's code by replacing its code with our own, because if a new feature is ever added, that feature wouldn't be present in our overwritten code! There are many more cases where this is a problem.
2. **The code is compiled.** Minecraft is written in normal, readable Java, but when it is downloaded by the launcher, it is downloaded as a compiled "jar file" which is optimized for performance. The jar file contains what is called **bytecode**. To change Minecraft's code, we have to work with this bytecode, and that's often harder than it sounds.

Mixin is a "bytecode weaving" library that seeks to mitigate these problems as much as possible, with a clever framework and helpful debugging tools. It also streamlines the process greatly and makes it easier than ever before to change Minecraft's bytecode. Each class we write using Mixin is called a "mixin". There are actually two very different ways mixins allows us to change bytecode:

1. **Interface injection**, making an external class implement our own interface.
2. **Callback injection**, adding our own code to an external method.

I will explain each one and how recode uses them.

## Interface Injection: *Exposing* Minecraft's Implementation

## Callback Injection: *Modifying* Minecraft's Implementation
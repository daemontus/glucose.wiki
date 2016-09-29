This page describes the problems that Glucose is trying to solve and how it relates to other similar libraries out there. (Some of the problems are inspired by the famous [Advocating Agains Android Fragments](https://medium.com/square-corner-blog/advocating-against-android-fragments-81fd0b462c97#.vqial3uth)).


### Fragment lifecycle is a complicated mess

The way Fragments are designed introduces too many uncertainties, especially when writing asynchronous code. Most of the time, you have to consider an incredible amount of stuff:
 - Is the fragment attached to an activity?
 - Are the arguments properly initialised?
 - Does it have a view (yet)?
 - Is the state restored?
 - Are the children restored?
 - Is it retained?
 - How about transitions and shared views?
 - Context or fragment leaks?
 - ...

If you combine this with FragmentTransactions, Child Fragments and overall ambiguity of the documentation in terms of when/how are things executed, you can get lost very fast. (Oh, and in case you get too comfortable, the semantics might change slightly between versions.)

We need a full lifecycle, state and configuration handling to implement quality apps. However, Fragments mix these with other subsystems and specific features in an unpredictable and confusing way.

### Fragment transactions are too restrictive and vague at the same time

With material design, Google set the bar for beautiful and functional animations. In order to actually implement these animations, it had to introduce several extensions to the existing animation API (mainly shared views). However, even considering these additions, the whole Fragment transaction and animation mechanism feels restrictive and poorly documented, especially with respect to the rest of the lifecycle.

Moreover, the way most transactions are executed (asynchronously), you have very little control over what happens if they fail or how to handle multiple transitions committed concurrently (Want to confuse a poorly written app? Try double clicking.).

We need fast, asynchronous, exclusive, possibly long running transactions. But they should be more expressive and safer.

### Fragment composition is still rather awkward

Fragments were initially designed to only support a flat hierarchy. This was later fixed with ChildFragmentManager [[1](http://stackoverflow.com/a/13391769/2015751)]. However, the management of back stacks, state restoration, configuration changes, activity results and permission requests remains a bit mysterious. (Under which conditions are child fragments restored automatically? Why aren't child fragments receiving notifications about activity results? ...)

This creates a situation in which Fragments often rely on being attached to a specific parent or specific context which cripples the overall reusability.

### Support library is getting gigantic and a little useless

The Android Support Library is huge. Even though most of the new features are added as separate modules, you are still looking at a 20-30k methods that will end up in your APK no matter what. Even if you are developing for the latest and greatest Androids. Even if all you need is the RecyclerView. Of course a lot of it will be later cleaned by ProGuard. But it still clogs the project and build pipeline with unnecessary code, dependencies and overall complexity.

Not using Dialogs? Don't include them. Don't need fragments? Don't include them. Running only on Android 5? Why bother with code designed for Gingerbread?

### Configuration changes aren't granular

When changing configuration of an app (mostly screen rotation), Android defensively saves and recreates the whole activity in order to make sure all resources are properly updated. In a complex app, this can be a very costly, sometimes impossible process (not everything can be saved in the state, especially video playback and WebViews suffer from configuration changes greatly). An alternative is to handle the configuration change manually (might result in an extremely complex UI) or use retained Fragments (See issue 1). Anyway, if you have to decide between recreating most of your UI by hand or restarting the video playback, the user experience will suffer.

### Fragment reuse is tricky

Let's face it, most apps have maybe three or four screens that are being recreated constantly as you go from master to detail, more detail, back to master and then again to detail. Sometimes, recreating the Fragments is necessary, because the layouts are highly dynamic. But most of the content consumed on mobile devices is stil rather static (at least with regards to layout hierarchies).

In order to reuse those constantly recreated fragments, you have to make sure they are properly created, attached, detached, reinitialised, reattached... In combination with FragmentTransactions, overall not a great experience.

### RxLifecycle is asynchronous

RxLifecycle is a great library for cleaning up observables that shouldn't survive a specific lifecycle change. However, the notifications they provide are asynchronous. This means that in case you have an observable that is producing items fast enough during a lifecycle change, you are not guaranteed to receive the onCompleted notification before the change is completed. So in the end, you are processing items using an invalid context. (This is something the developers of RxLifecycle mention, but it is mostly ignored) This might be a rare problem, but as the old wisdom of concurrent programming says: "What can happen, will happen".

## Ok, so why don't you just use X?

Every library has its pros and cons. If you are happy with the one you are using, good for you. For the rest of us, there are a few things that still might be better:

### Poor compatibility with existing code
Many people have argued that even the lifecycle of an Activity is a bit too much and maybe we are better off just dropping a few steps. That is a valid argument. Sadly, it's not an argument that was raised when Android was created. This means most of the really complicated components still need the full lifecycle to work properly.

Another problem is that rewriting your app to work with existing frameworks usually requires you to rebuild the app from the ground up. That is something you can't often afford to do in a single step [[2](http://classicprogrammerpaintings.com/post/143434782830/the-allure-of-a-full-rewriteviktor-oliva-oil-on)]. A good Fragment replacement should therefore be able to cooperate with legacy parts of an app.

### Fixation on a specific MV\* paradigm
This is not a con as much as philosophical problem. Android Activities and Fragments were never designed to fit into some MV\* paradigm. Instead, they provide enough flexibility to support any of these paradigms. Existing MV\* frameworks therefore can't really serve as a Fragment replacements, since the Fragment is not a Controller (Or a ViewModel, Presenter, ...). Fragment is just a piece of infrastructure that supports MV\* best way it can.

### Too broad focus
Sometimes a framework is too much and all you need is a library. It's great to have a comprehensive solution for UI components, caching, cold storage, navigation, networking, etc. However, such frameworks often have a huge entry and exit costs in terms of time and knowledge. A good library should be light with a tight focus on one functionality. As Google marketing department reminds us a little too often: "Be different, not the same."

## What now?

Now you can have a look at Glucose [Design](https://github.com/daemontus/glucose/wiki/Design) page, to see how are these problems solved.
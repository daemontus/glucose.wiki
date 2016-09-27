This page describes the problems that Glucose is trying to solve and how it relates to other similar libraries out there.

Historically, Android Fragments have been through a lot and the end result isn't exactly pretty to look at. Most of it is nicely described in the famous [Advocating Agains Android Fragments](https://medium.com/square-corner-blog/advocating-against-android-fragments-81fd0b462c97#.vqial3uth), but sadly, that isn't everything.


### Fragment lifecycle is a complicated mess

Especially when writing asynchronous code. Most of the code that wants to do some meaningful work with the fragment should consider:
 - Is the fragment attached to an activity?
 - Does it have a view (yet)?
 - Is the state restored?
 - Are the children restored?
 - Is it retained?
 - Is there a possibility of a context or fragment leak?
 - ...

If you combine this with FragmentTransactions, Child Fragments and overall ambiguity of the documentation in terms of when/how are things executed, you can get lost very fast. (Oh, and in case you get too comfortable, the semantics might change slightly between versions.)

We need a full lifecycle, state and configuration handling to implement quality apps. But does it have to be this complex?

### Fragment transactions are too restrictive and vague at the same time

With material design, Google set the bar for beautiful and functional animations. However, the current fragment transactions are so constrained that most of the time you are just going to do a fade animation and be done with it. Of course, it isn't impossible to implement a more refined animations, but you have to be prepared for a fight. 

The way most transactions are executed (asynchronously), you have very little control of what happens if they fail or how to handle multiple transitions committed concurrently.

We need fast, asynchronous, exclusive, long running transactions. But they should be more expressive and safer.

### Fragment composition is still rather awkward

Fragments were initially designed to only support a flat hierarchy. This was later fixed with ChildFragmentManager [[1](http://stackoverflow.com/a/13391769/2015751)]. However, the management of back stacks, state restoration, configuration changes, activity results and permission requests remains a bit mysterious. (Under which conditions are child fragments restored automatically? Why aren't child fragments receiving notifications about activity results? ...)

This creates a situation in which Fragments often rely on being attached to a specific parent, making the reuse more complicated.

### Configuration changes aren't granular

When changing configuration of an app (mostly screen rotation), Android defensively saves and recreates the whole activity in order to make sure all resources are properly updated. In a complex app, this can be a very costly, sometimes impossible process (not everything can be saved in the state, especially video playback and WebViews suffer from configuration changes greatly). An alternative is to handle the configuration change manually. However, if you have to decide between recreating most of your UI by hand and restarting the video playback, the user experience will suffer.

### Fragment reuse is tricky

Let's face it, most apps have maybe three or four screens that are being recreated constantly as you go from master to detail, more detail, back to master and then again to detail. Sometimes, recreating the Fragments is necessary, because the layouts are highly dynamic. But most of the content is usually static.

In order to reuse those constantly recreated fragments, you have to make sure they are properly created, initialised, attached, detached, reinitialised, reattached... In combination with FragmentTransactions, overall not a great experience.

### RxLifecycle is asynchronous

RxLifecycle is a great library for cleaning up observables that shouldn't survive a specific lifecycle change. However, the notifications they provide are asynchronous. This means that in case you have an observable that is producing items fast enough during a lifecycle change, you are not guaranteed to receive the onCompleted notification before the change is completed. So in the end, you are processing items using an invalid context. (This is something the developers of RxLifecycle mention, but it is something not many people realise) This might be a rare problem, but as the old wisdom of concurrent programming says: "What can happen, will happen".

## Ok, so why don't you just use X?

There has been a lot of proposals for Fragment alternatives (Conductor, Mosby, Flow come to mind, but certainly aren't the only ones) and we can probably conclude there is no perfect solution to the problem. However, there are objections against those libraries too. They might not be important to you, but they might as well be a deal breaker for someone else:
 - No transactions, or the mechanism isn't very different from Fragments. So you are either stuck writing a lot of concurrent code, or dealing with the same problems as before. 
 - The lifecycle of the components is too simple. Usually you don't need it. But what if you have an existing component that desperately needs an onStart and onResume callback? 
 - Most of these libraries look amazing in isolation, but with all the legacy code in the wild, you might just end up creating a bunch of new problems.
 - Too much boilerplate code and over-engineering. This is very subjective, but sometimes people play it a little too safe and you end up with the "react" effect, when the learning curve is as steep as Ackerman function and an empty project already contains 20 classes. Some might say this is necessary for good testing. Some might say this kills prototyping. In the end it's for you to decide the scale of your project.

## What now?

Now you can have a look at Glucose Design page, to see how are these problems solved.
This document explains the high-level design of Glucose (for more detailed info and code examples, see Implementation page). 

### Presenter

The key component of Glucose is the **Presenter**. Each Presenter manages a certain part of UI via an associated View hierarchy. As opposed to a Fragment, Presenter is **connected to it's View and Context at all times** (that is, until destroyed) - similar to a ViewHolder. 

Each Presenter also has **Arguments**. Arguments can be mutable and are represented by one **Bundle of state variables** (Fragments have an internal state, arguments Bundle and saved state Bundle - much more state info to be worried about). Presenter and Arguments are be separable - meaning that a specific Presenter instance can be attached to several state bundles during it's lifecycle (of course, only to one at a time). This mechanism ensures that Presenters can be cached and reused as often as needed (unless specified otherwise). 

Presenters are organized into a tree structure using **PresenterGroups**. Similar to ViewGroups, PresenterGroups are also full Presenters extended with the ability to host child Presenters. Each such tree is planted in a **PresenterHost** (hosting all Presenters in the tree). The host is usually an Acitivty or a Fragment.

Finally, every Presenter also implements a **LifecycleHost** and **ActionHost**. These functionalities are discussed in their respectable sections.

#### Presenter Lifecycle

Presenter is always in one of these states: **Destroyed, Alive, Attached, Started or Resumed**. The states are ordered, so you can use constructs such as `presenter.state > ATTACHED` (presenter is at least started). State transitions are allowed only between adjacent states and once Presenter becomes Destroyed, it can't be "resurrected". For more info, see this lifecycle diagram:

![Lifecycle](https://github.com/daemontus/glucose/blob/master/static/lifecycle.jpg)

##### Attaching new Presenters

Before being fully ready, each presenter has to go through these steps:

 - If no instance is available in cache, new Presenter is created by PresenterFactory (managed by a PresenterHost) - at this point, only constructor is called and state-independent stuff (resources, empty adapters, etc.) can be prepared.
 - Arguments bundle is attached to the Presenter (onAttach) - it now has an internal state, so all the content can be initialized, similar to the onCreate callback in Fragments and Activities.
 - Presenter's View is added to the main View hierarchy - there is no callback for this operation, but it is guaranteed to happen after onAttach and before onStart.
 - The onStart and onResume callbacks are called to mirror the state of the current Activity

And a similar flow of course exists in the oposite direction:

 - The onPause/onStop are called before any of this happens.
 - After onStop, the View is removed from the view hierarchy.
 - 

However, you usually don't need to explicitly do any of this, since the PresenterGroup provides nifty `attach` and `detach`

Usually, you don't want to do all of this yourself. 

Each Presenter is created with a View and a **PresenterHost** reference (PresenterHost serves as a Context wrapper). However, you should never create Presenters directly. Presenter should be created only using a **PresenterFactory** provided by the PresenterHost to which the new Presenter will be attached. PresenterFactory can create presenters either by using provided constructors or using reflection (looking for a constructor with the signature: `host: PresenterHost, parent: ViewGroup`). It also serves as a cache, so the detached instances (state < attached) of Presenters can be reused. 

However, unless you are absolutely certain, you shouldn't use the PresenterFactory directly either. The Presenter you obtain from the PresenterFactory is not attached to any Arguments and isn't part of the main View hierarchy yet. So it is your job to initialize it properly and to take care of possible errors during initialization. In case you fail to do this, you can run into Presenter leaks. Although not as severe as Activity leaks, Glucose detects any leaked presenters when the host is destroyed and notifies you via an exception.

Most of the Presenters you will be creating will reside in PresenterGroups. PresenterGroup provides a separate `attach` and `detach` methods. The`attach` method creates new presenter and attaches it to given Arguments and to the View hierarchy (`detach` works in reverse - detaching the view and the state and recycling the presenter). 

##### Main Lifecycle

As soon as the Presenter is attached, it is receiving lifecycle information from the host and mirrors the lifecycle of the Activity. Here you can rely on all your typical onBackPressed, onResume, onPause, onActivityResult, etc. notifications, just as in a regular Activity. 

##### Cleaning up the Presenter

When the Presenter is detached (it is removed from the main hierarchy and the state Arguments), you should clean up all internal state (except for arguements) so that it can be safely reattached later (unless you specified that it shouldn't be recreated using the `canBeReused` flag). In case the host is being destroyed, all Presenters in the main hierarchy will be automatically detached and recycled, so you don't have to worry about clean up. 

#### Presenter state
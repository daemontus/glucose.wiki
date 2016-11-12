This document explains the high-level design of Glucose (for more detailed info and code examples, see Implementation page). 

### Presenter

The key component of Glucose is the **Presenter**. Each Presenter manages a certain part of UI via an associated View hierarchy. As opposed to a Fragment, Presenter is **connected to it's View and Context at all times** (that is, until destroyed) - similar to a ViewHolder. 

Each Presenter also has **Arguments**. Arguments can be mutable and are represented by one **Bundle of state variables** (Fragments have an internal state, arguments Bundle and saved state Bundle - much more state info to be worried about). Presenter and Arguments should be separable - meaning that a specific Presenter instance can be attached to several state bundles during it's lifecycle (of course, only to one at a time). This mechanism ensures that Presenters can be cached and reused as often as needed (unless specified otherwise). 

Presenters are organized into a tree structure using **PresenterGroups**. Similar to ViewGroups, PresenterGroups are also full Presenters extended with the ability to host child Presenters. Each such tree is planted in a **PresenterHost** (hosting all Presenters in the tree). The host is usually an Acitivty or a Fragment.

Finally, every Presenter also implements a **LifecycleHost** and **ActionHost**. These functionalities are discussed in their respectable sections.

#### Presenter Lifecycle

Presenter is always in one of these states: **Destroyed, Alive, Attached, Started or Resumed**. The states are ordered, so you can use constructs such as `presenter.state > ATTACHED` (presenter is at least started). State transitions are allowed only between adjacent states and once Presenter becomes Destroyed, it can't be "resurrected" (see lifecycle diagram for graphical representation). 

Each Presenter is created with a View and a **PresenterHost** (PresenterHost serves as a Context wrapper). You should never create Presenters directly. Presenter should be created only using a **PresenterFactory** provided by the PresenterHost to which the new Presenter should be attached. PresenterFactory can create presenters either by using provided constructors or using reflection (looking for a constructor with this signature: `host: PresenterHost, parent: ViewGroup`). It also serves as a cache, so the created Presenters can actually be reused instances. 

However, unless you are absolutely certain, you shouldn't use the PresenterFactory directly either. Instead, use `attach` and `detach` methods provided by the PresenterGroup. These methods will ensure the new Presenter is safely created and attached to some existing Arguments, avoiding Presenter leaks in case of error if possible.
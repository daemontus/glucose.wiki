This document explains the high-level design of Glucose. 

The central component of Glucose is the **Presenter**. Each Presenter is responsible for managing a certain part of UI and has therefore an associated View hierarchy. Compared to a Fragment, Presenter is always connected to its view (and this view cannot change) - similar to the way ViewHolders work. A part from holding a View, each Presenter also implements interface defined by these two components:
 - **LifecycleHost**: Responsible for tracking the state of the component and providing lifecycle notifications.
 - **ActionHost**: Responsible for serialising potentially long running operations, like animations and other UI changes.

These two components have each a separate section later in this document.

All valid presenters live inside a **PresenterHost**. Each PresenterHost provides a factory for creating and caching presenters (which you hopefully won't ever use directly) and manages the root of the presenter hierarchy, providing lifecycle notifications and other necessary "life support".

For simplicity, the Presenter is not able to host child Presenters. If your Presenter will hold children, Glucose provides a **PresenterGroup**. PresenterGroup is a subclass of Presenter which provides additional support for managing nested child Presenters, forming a tree structure, similar to the View hierarchy.

Overall, the architecture can be summarised using this image:

![Component Overview](/daemontus/glucose/raw/master/static/component_hierarchy.jpg)




Each Presenter adheres to a set of **invariants** that make it safe and well defined:
 - The Presenter is connected to a view at all times.
 - Every 
 - The Presenter is connected to a Host until it is destroyed.
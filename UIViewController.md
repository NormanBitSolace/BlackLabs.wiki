### UIViewController
[Source](https://github.com/NormanBitSolace/BlackLabs/blob/master/Sources/BlackLabs/UIViewController.swift)

***

* Load a `UIViewController` of type `T` with storyboard. Assumes that the storyboards Storyboard ID has the same name as the storyboard and that the storyboard has been marked as Is Initial View Controller.
* Helper to show `okAlert()`.
* Static `topMostController()`.
* `isTopViewController`.
* `viewFromClassName()`.
* `setLargeNavigation`.
* `email` sends an email with app name, version and device model name as subject.
* Helper methods for `UIBarButtonItem`s.
* Useful for debugging `viewWillAppear`, `printTransitionStates()` logs a VC's transition state so it can be determined if the VC is showing for the first time or after another presented VC is dismissed.
 
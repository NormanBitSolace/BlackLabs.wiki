### UIViewController
[Source](https://github.com/NormanBitSolace/BlackLabs/blob/master/Sources/BlackLabs/UIViewController.swift)

***

Useful view controller functionality. Helpers to use nav bar buttons.

### loadStoryboard
Loads a `UIViewController` of type `T` with storyboard. Assumes that the storyboards Storyboard ID has the same name as the storyboard and that the storyboard has been marked as Is Initial View Controller. Ensures views are loaded and IBOutlets connected.

Usage:
```swift
if let vc: ModalAlertViewController = UIViewController.loadStoryboard("ModalAlert") {
    vc.view.tintColor = UIColor.iOS7BlueColor()
    vc.alertTitle = message
    self.navigationController?.present(vc, animated: true) {
            let round = PlayerProgress.getAvailableRound()
            self.solarSystemView.update(round: round)
            self.tableView.reloadData()
    }
}

```

### okAlert
Easily display an alert with OK button, optional title, message, and completion.

Usage:
```swift
okAlert(title: "This device is not setup to send email yet.")
```

### email
Easily present email.

Usage:
```swift
email(address: "test@gmail.com", subject: "Swift UI rocks!")
```

### printTransitionStates
Easily view states when entering a view controller, this can help determine if viewWillAppear is being called because of a push or after a modal or popover is complete.

Usage:
```swift
email(address: "test@gmail.com", subject: "Swift UI rocks!")
```

### setLargeNavigation
Set navigation controller size, iOS 11 added a large option.

### topMostController
Access the front most view controller.

### UIButtonItem
Convenience methods for `UIButtonItem`.
